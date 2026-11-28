# Runtime tracing

Read this file in step 3 or step 9 when the code is Go, or when the behavior
crosses more than one service.

Flags differ between versions of a tool. Before you rely on a flag from this
file, confirm it with the help output of the tool, such as
`go tool trace -help`.

## Contents

- Go: which tool answers which question
- Go: commands
- A behavior that crosses services

## Go: which tool answers which question

| The question | The tool |
|:-------------|:---------|
| Which lines did this scenario execute? | Coverage of one test |
| In what order did things happen, and with what values? | A debugger (`dlv`) or temporary log lines |
| Which goroutine blocked, on what, and for how long? | The execution tracer |
| Where does the time or the memory go? | A CPU or heap profile |
| Do two goroutines access the same data without a lock? | The race detector |

Use the execution tracer for questions about latency and the life of a
goroutine. Use a profile for questions about where resources are spent. The
two tools answer different questions.

## Go: commands

Record the lines that one test executed:

```bash
go test -run '^TestName$' -coverprofile=cover.out ./path/to/pkg
go tool cover -func=cover.out
```

Add `-coverpkg=./...` when the test drives code in other packages.

Record an execution trace of one test:

```bash
go test -run '^TestName$' -trace=trace.out ./path/to/pkg
go tool trace trace.out
```

`go tool trace trace.out` starts a web interface, which an agent without a
browser cannot read. To read a trace as text, write one of its profiles and
read it with `pprof`:

```bash
go tool trace -pprof=sync trace.out > sync.pprof
go tool pprof -top sync.pprof
```

The profile types are `net`, `sync`, `syscall`, and `sched`.

To read the single events of a trace as text, print them:

```bash
go tool trace -d=parsed trace.out | head -200
```

The output is long, so filter it for the goroutine or the function that the
question is about.

Check for data races on the path:

```bash
go test -race -run '^TestName$' ./path/to/pkg
```

Record a CPU profile of one test:

```bash
go test -run '^TestName$' -cpuprofile=cpu.out ./path/to/pkg
go tool pprof -top cpu.out
```

In concurrent Go code, start from one request, one goroutine, one channel,
or one `context` and its children. Follow that one thing through its state
changes before you read whole packages.

Delete the trace, profile, and coverage files when the investigation ends,
unless the user asks to keep them.

## A behavior that crosses services

Treat one trace ID as the starting point from step 2.

1. Find one request that shows the behavior, and get its trace ID from the
   tracing system, the logs, or a response header.
2. List the services and the operations on the trace, in order. This list is
   the path for step 4.
3. Mark each point on the path where control passes to another service, or
   where state changes.
4. For each marked point, find the code in that service that handles the
   operation. Search for the operation name, the route, or the message type.
5. Do steps 4 to 6 of the method on that code.

A sampled trace shows one request. Other requests can take other paths, so
step 5 of the method matters even more here: check the retries, the
timeouts, the fallbacks, and the consumers that this one request did not
reach.

For a change that crosses services, the map must also hold the things that
the compiler does not check:

- the consumers of each API and each message that the change touches;
- the schemas and the stored data;
- the caches;
- the order in which the services must be deployed;
- the metrics, the dashboards, and the alerts that read the changed behavior.

When no tracing system is available, follow one request by a shared
identifier in the logs of each service, such as a request ID.
