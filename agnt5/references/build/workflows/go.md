# Go workflows and functions

Verified against `github.com/agnt5dev/sdk-go` **v0.12.1** (SDK source, not the product docs —
the docs understate Go in places). Import path: `github.com/agnt5dev/sdk-go/agnt5`.

> **v0.12.0 removed `agnt5.Task` and `agnt5.TaskWithKey`.** Code that uses them no longer
> compiles. Rewrite `agnt5.Task(ctx, "charge", in, Charge)` as
> `agnt5.Step(ctx, "charge", func(ctx *agnt5.Context) (Receipt, error) { return Charge(ctx, in) })`,
> and change any `Step` closure that takes `context.Context` to take `*agnt5.Context`.

## Concept map

| Python (overview.md) | Go |
|---|---|
| `@workflow` / `@function` | `agnt5.RegisterWorkflow(worker, name, handler, opts...)` / `agnt5.RegisterFunction(...)` — explicit, each returns `error` |
| `ctx: WorkflowContext` / `FunctionContext` | `ctx *agnt5.Context` (one type for every component; it is also a `context.Context`) |
| `await ctx.step(fn, *args, key=...)` | `agnt5.Step(ctx, name, func(ctx *agnt5.Context) (T, error) { return fn(ctx, in) })` / `agnt5.StepWithKey(ctx, name, key, func...)` |
| `ctx.run(fn, ...)`, `ctx.task()` | none |
| `ctx.parallel / gather / batch / map` | none — goroutines + `sync.WaitGroup` + keyed steps (recipe below) |
| `await ctx.sleep(seconds, name=...)` | `ctx.Sleep(d, agnt5.WithSleepKey(name)) error` — **return its error** |
| `ctx.state`, `ctx.session.state`, `ctx.user.state` | `ctx.State()`, `ctx.State().Scope(agnt5.StateScopeSession, ns)`, `Scope(agnt5.StateScopeUser, userID)` |
| `ctx.activation.idempotency_key` | `agnt5.ActivationFromContext(c)` / `ctx.Activation()` → `.IdempotencyKey` |
| `retries=3, backoff="exponential"` | `agnt5.WithRetry(3, 500, 10000)`, `agnt5.WithBackoff("exponential", 2.0)` |
| `timeout_ms=` | none — `context.WithTimeout` inside the handler |
| `cron=`, `triggers=[...]` | `agnt5.WithCron("0 9 * * *")`, `agnt5.WithTriggers(agnt5.EventTrigger(...), agnt5.WebhookTrigger(...))` |
| `chat=True` | none — `agnt5.NewChatBot` + `RegisterChatBot`, see [webhooks-integrations](../webhooks-integrations/overview.md) |
| `ctx.attempt`, `ctx.run_id`, `ctx.logger` | `ctx.Attempt()`, `ctx.RunID()`, `ctx.Logger().Info(msg, "k", v)` |

## Handlers and registration

```go
type OnboardingInput struct {
    UserEmail string `json:"user_email" description:"Address of the new user"`
    Plan      string `json:"plan,omitempty"` // omitempty => optional in the published schema
}

type OnboardingOutput struct {
    Status    string `json:"status"`
    AccountID string `json:"account_id"`
}

func OnboardingWorkflow(ctx *agnt5.Context, in OnboardingInput) (OnboardingOutput, error) {
    account, err := agnt5.Step(ctx, "create_account", func(ctx *agnt5.Context) (Account, error) {
        return CreateAccount(ctx, CreateAccountInput{Email: in.UserEmail})
    })
    if err != nil {
        return OnboardingOutput{}, err
    }
    if _, err := agnt5.Step(ctx, "send_email", func(ctx *agnt5.Context) (bool, error) {
        return SendEmail(ctx, SendEmailInput{To: in.UserEmail})
    }); err != nil {
        return OnboardingOutput{}, err
    }
    return OnboardingOutput{Status: "done", AccountID: account.ID}, nil
}

// main.go — registration is explicit; there is no auto_register.
must(agnt5.RegisterWorkflow(worker, "onboarding_workflow", OnboardingWorkflow))
must(agnt5.RegisterFunction(worker, "send_email", SendEmail,
    agnt5.WithRetry(3, 500, 10000),          // maxAttempts, initial ms, max ms
    agnt5.WithBackoff("exponential", 2.0),   // "constant" | "linear" | "exponential", multiplier
))
```

Handler shape is always `func(ctx *agnt5.Context, in In) (Out, error)`; `In`/`Out` are decoded
and encoded with `encoding/json`. The JSON Schema is inferred by reflection: exported fields,
`json` tag names, `omitempty`/`omitzero` → not required, `description:"..."` and `format:"..."`
struct tags are copied into the schema, `time.Time` → `date-time`, `map` → `object`, `any` → `{}`.
Override with `agnt5.WithInputSchema(map[string]any{...})` / `WithOutputSchema`. Other options:
`WithComponentMetadata`, `WithComponentConfig`, `WithCron`, `WithTriggers`. Returning an error
fails the run (retries per `WithRetry` when the runtime invokes the component directly).
`agnt5.RegisterRaw(worker, name, agnt5.ComponentTypeFunction, func(*agnt5.Context, []byte) ([]byte, error))`
is the untyped escape hatch.

## Steps: the unit of durable work

```go
// Step: checkpoint around a closure. To run a registered function handler as a step, call it
// from the closure; the same Go function can still be registered standalone.
ids, err := agnt5.Step(ctx, "fetch_top_ids", func(ctx *agnt5.Context) ([]int, error) {
    return FetchTopIDsFunction(ctx, FetchTopIDsInput{Limit: 5})
})

// Any closure works; T must survive a JSON round trip.
stories, err := agnt5.Step(ctx, "fetch_stories", func(sc *agnt5.Context) ([]Story, error) {
    return fetchAllStories(sc, ids)
})

// Keyed variant for loops, branches and goroutines: key = stable per-item identity.
summary, err := agnt5.StepWithKey(ctx, "summarize", strconv.Itoa(story.ID),
    func(sc *agnt5.Context) (SummarizedStory, error) {
        return SummarizeFunction(sc, SummarizeInput{Story: story})
    })
```

| Call | Checkpointed | Notes |
|---|---|---|
| `agnt5.Step` / `StepWithKey` | yes | a `workflow.step.<name>` span; retries with the policy of the registered function of the same name (below) |
| `fn(ctx, in)` called directly | no | re-runs on every replay — the same mistake overview.md warns about |

**Retries inside a workflow.** Since v0.12.0, a `Step` named after a function registered with
`WithRetry`/`WithBackoff` retries its closure with that policy. Register the function under the
same name you give the step (`RegisterFunction(worker, "send_email", SendEmail, WithRetry(...))`
and `Step(ctx, "send_email", ...)`). A step whose name matches no registered function runs once.
A retried attempt re-runs the whole closure, including unkeyed nested steps, so key nested work
that must not run twice.

- Without a key, the checkpoint key is the step name plus a call-order ordinal. Any loop,
  branch, goroutine or reorderable call needs `*WithKey` with a key that is unique per item and
  stable across code changes (an ID, not a slice index). Reusing a key with different durable
  semantics returns `agnt5.ErrNondeterministicReplay`.
- Step results are serialized to the checkpoint: use exported fields with `json` tags.
  Unexported fields encode as `{}` and come back zero on replay.
- Both `Step` and `StepWithKey` hand the closure a step-scoped `*agnt5.Context` (it is still a
  `context.Context`). Use the closure's context, not the outer `ctx`, for nested work such as
  agent runs, so it is recorded under the step.
- Signatures: `Step[T](ctx *agnt5.Context, name string, fn func(*agnt5.Context) (T, error))`,
  `StepWithKey[T](ctx *agnt5.Context, name, key string, fn func(*agnt5.Context) (T, error))`.
- `agnt5.NewStep(name, handler)` + `DeclaredStep.Execute(ctx, input, key)` (v0.11.0+) declare a
  typed step once and run it with an explicit key; use it when the same step runs from many
  places.

## Running in parallel

There is no `ctx.parallel/gather/batch/map`. Two recipes:

**Per-item durable (preferred for 10+ items or expensive items).** Keyed steps are the SDK's
fan-out primitive (`StepWithKey` doc comment, CHANGELOG 0.6.0); run them from
goroutines with your own semaphore:

```go
func summarizeAll(ctx *agnt5.Context, stories []Story) ([]SummarizedStory, error) {
    out := make([]SummarizedStory, len(stories))
    errs := make([]error, len(stories))
    sem := make(chan struct{}, 5) // max_concurrency
    var wg sync.WaitGroup
    for i, story := range stories {
        wg.Add(1)
        go func(i int, story Story) {
            defer wg.Done()
            sem <- struct{}{}
            defer func() { <-sem }()
            out[i], errs[i] = agnt5.StepWithKey(ctx, "summarize", strconv.Itoa(story.ID),
                func(sc *agnt5.Context) (SummarizedStory, error) {
                    return SummarizeFunction(sc, SummarizeInput{Story: story})
                })
        }(i, story)
    }
    wg.Wait()
    return out, errors.Join(errs...) // continue_on_failure: filter errs instead of joining
}
```

**Coarse (what the shipped Go templates do).** One `agnt5.Step` around a `sync.WaitGroup`
fan-out. Simpler, but a restart re-runs the whole group, model calls included. Fine for 2–5
cheap branches (the `ctx.parallel` case); avoid for per-item LLM work.

## Durable sleep

```go
if err := ctx.Sleep(24*time.Hour, agnt5.WithSleepKey("wait_24h")); err != nil {
    return Output{}, err // under the durable runtime this is a suspension; the run resumes here later
}
```

Like `AskUser`, `Sleep` returns an error the handler must propagate; on replay a completed timer
returns `nil` immediately. Without a durable runtime (plain local process) it blocks in-process
and honours `ctx.Done()`. `time.Sleep` is never checkpointed. On a deployed worker the run
reports `agnt5.RunStatusPaused` while it sleeps, the same status as an `AskUser` question;
[human-in-the-loop](../human-in-the-loop/overview.md) shows how to tell them apart before resuming. Under local
`agnt5 dev` a Go `ctx.Sleep` does not suspend (the run shows `assigned`).

## State

```go
if err := ctx.State().Set(ctx, "phase", "started"); err != nil { return Output{}, err }
phase, err := ctx.State().GetString(ctx, "phase")          // Get(ctx, key) (any, error) also exists
if errors.Is(err, agnt5.ErrStateNotFound) { /* unset */ }

visits := ctx.State().Scope(agnt5.StateScopeSession, "visits") // Session | User | Global | Run
raw, err := visits.Get(ctx, "count")                            // numbers come back as float64
```

`StateManager` methods: `Get`, `GetString`, `Set`, `Delete`, `List`, `Scope`. Values round-trip
through JSON, so decode numbers as `float64` (or store strings). Memory (`ctx.Memory()` KV /
working / conversation) is covered in [agents-tools](../agents-tools/overview.md).

## Idempotent side effects

```go
func chargeCustomer(c context.Context, orderID string, total int) (Charge, error) {
    key := "charge:" + orderID
    if act, ok := agnt5.ActivationFromContext(c); ok && act.IdempotencyKey != "" {
        key = act.IdempotencyKey // ActivationExecution{ActivationID, Attempt, IdempotencyKey}
    }
    return stripeCharge(c, orderID, total, key)
}
```

`ActivationFromContext` works on the context handed into a step or tool; `ctx.Activation()` is
the method form on `*agnt5.Context`.

## Triggers and streaming

`agnt5.RegisterWorkflow(worker, "daily_report", DailyReport, agnt5.WithCron("0 9 * * *"))` —
give the input struct only optional fields; the scheduled payload is not verified to carry any.
Event/webhook triggers, payload shape and `TriggerSpec` options: [webhooks-integrations](../webhooks-integrations/overview.md).
Pauses: [human-in-the-loop](../human-in-the-loop/overview.md). Streaming: `ctx.Output(delta)` emits `output.delta`
(`ctx.IsStreaming()` tells you whether anyone listens); built-in model providers do not stream,
so agent text is not streamed token by token.

## Not available in Go

`ctx.parallel/gather/batch/map`, `ctx.run`, `timeout_ms`, `chat=True`, sync-function
thread-pool wrapping, `ctx._is_replay`, `ctx.user.state` helper (use `Scope`), retry options
on the step call itself (a step reuses the policy of the registered function with its name),
`Worker(auto_register=True)`.

## Go pitfalls for this guide

- A step only retries when its name matches a function registered with `WithRetry`. Name the
  step after the registered function; otherwise the first error fails the step. (Before
  v0.12.0 the policy was ignored inside workflows.)
- No timeout option: wrap external calls with `context.WithTimeout(ctx, d)`; the run's own
  deadline still applies through `ctx.Done()`.
- Unkeyed steps inside goroutines or `if` branches match the wrong checkpoint on replay. Use
  `*WithKey`.
- Step and state values are JSON: unexported fields vanish, ints become `float64` on the way
  back from `State().Get`.
- Forgetting to `return` the error from `ctx.Sleep`/`ctx.AskUser` turns a durable pause into a
  no-op.
- Returning `error` from a `Step` closure fails the step (and, if unhandled, the run); there is
  no per-item error collection — build it yourself as in the fan-out recipe.
