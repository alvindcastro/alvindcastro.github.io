---
title: "Tracing a local AI coding agent with OpenTelemetry"
date: 2026-12-29T12:00:00Z
---

In April I asked [pi, the coding agent I run on my desktop](https://alvindcastro.github.io/blog/notes-on-local-coding-agent/), to write a Go program that printed `Hello from pi`. It created `hello.go` and I ran `go run hello.go` to check the output. My contribution to testing that particular piece of software involved reading three words. This time I’d give pi a little more of the work.

> Update `hello.go` to greet the person named on the command line. Check that `go run hello.go Alvin` prints `Hello, Alvin` and that `go run hello.go` still prints `Hello from pi`. Run both commands.

I’m interested in how much time pi spends waiting for the model while it works on that change. I’m also curious how much confidence I should have in the result. The program could print `Hello, Alvin` for every name you give it and pass both checks.

## One prompt, several trips to Qwen

I’m running a quantized copy of Qwen3-30B-A3B with `llama.cpp` under WSL2. In April I measured about 7.3 tokens per second on my RTX 4060 Ti with 8 GB of VRAM. That gave me a pretty good idea of how quickly I could expect to see text appear on the screen.

Quite a bit can happen before pi tells me both checks passed. Qwen might ask pi to read `hello.go`. Pi opens the file and sends its contents back to Qwen in another request. Qwen can now propose an edit. By the time pi has applied it, run the two commands and sent their output back, the model may have seen my original instructions several times.

Pi was already talking to `llama.cpp` over HTTP. To time each of those requests, I wrote a small reverse proxy in Go and changed one line in `~/.pi/agent/models.json`.

```diff
- "baseUrl": "http://localhost:8001/v1",
+ "baseUrl": "http://localhost:8080/v1",
```

The proxy listens on port 8080 and forwards requests to `llama.cpp` on port 8001. I used `otelhttp` and the OpenTelemetry Go SDK to give each chat completion its own span. The proxy sends traces and metrics over OTLP to SigNoz, which I run locally in Docker.

## What I can get from the response

The HTTP span gives me the start time, duration and status of the request. A `200 OK` could mean that Qwen has just asked pi to open a file. To tell how that turn ended, I look at `finish_reason` on the returned choice. For a tool request I’d expect to see `tool_calls`.

I also record the model name and, when the server supplies them, the counts in `usage.prompt_tokens` and `usage.completion_tokens`. There’s a small wrinkle in [the way `llama.cpp` streams the response](https://github.com/ggml-org/llama.cpp/blob/2bbde6cd123cb9e344cb7fe4f58746c7f28a204d/tools/server/server-task.cpp#L489-L516). With usage reporting enabled, the last two chunks can look like this. I’ve left out the unrelated fields and used illustrative counts.

```text
data: {"choices":[{"index":0,"delta":{},"finish_reason":"tool_calls"}]}

data: {"choices":[],"usage":{"prompt_tokens":3100,"completion_tokens":18}}
```

By the time the token counts arrive, the `choices` array is empty. The proxy needs to pick up `choices[0].finish_reason` as it goes by and associate both pieces of information with the same request.

I leave the prompts and responses out of the traces by default. As soon as pi opens a file, the next request can contain a good chunk of my source code. I already have a copy of that in Git.

## The six seconds the proxy can’t explain

Suppose pi makes four calls to change the greeting. These timings and token counts are illustrative. The clock starts when the first request reaches the proxy.

| Request | Start | End | Duration | Prompt tokens | Finish reason |
| --- | ---: | ---: | ---: | ---: | --- |
| 1 | 0 s | 4 s | 4 s | 1,200 | `tool_calls` |
| 2 | 4 s | 22 s | 18 s | 2,800 | `tool_calls` |
| 3 | 22 s | 25 s | 3 s | 3,100 | `tool_calls` |
| 4 | 31 s | 36 s | 5 s | 3,400 | `stop` |

The second request alone takes half the time in the table. All four together account for 30 of the 36 seconds. I’m more interested in the six seconds between the end of request three and the start of request four.

My first guess would be that pi spent those six seconds running the program twice. The proxy can tell me when Qwen asked to use a tool and when pi next contacted the model. To check my guess, I’d put the next span in pi, around the code that starts a shell command and waits for it to finish. Then I could line up the command times with that gap in SigNoz.

The four requests add up to 10,500 prompt tokens. That figure can include the same instructions four times. If I want to know how close I got to filling my 32k context window, I’d look at each prompt and the room it left for a response. The largest prompt here was 3,400 tokens.

## A test I’d keep out of the prompt

At Douglas College I built a platform in Java and Spring Boot to run Playwright tests against Ellucian Banner. I added AI-generated summaries to help us investigate failures. The assertions in the tests still determined whether they passed. I like that arrangement here, too.

I can save this Bash script outside the directory pi is working in and run it from the directory containing the finished `hello.go`.

```bash
#!/usr/bin/env bash
set -eu

check_greeting() {
    local expected=$1 actual
    shift
    actual=$(go run hello.go "$@")
    if [[ "$actual" != "$expected" ]]; then
        printf 'Expected <%s>, got <%s>\n' "$expected" "$actual" >&2
        exit 1
    fi
}

check_greeting 'Hello from pi'
check_greeting 'Hello, Alvin' Alvin
check_greeting 'Hello, Grace' Grace
```

The first two checks are the ones I asked pi to run. The third gives me a way to catch an implementation that checks whether there’s an argument and never bothers to read it.

## What I’d time next

I’d like to try the same prompt with Qwen’s thinking mode on and off. I’d alternate between the two settings over several runs, starting each one with a fresh pi session and the original `hello.go`. I’d start the clock when I submit the prompt and stop it when pi reports back. That includes the time before the first request reaches the proxy and after the last response leaves it.

I’d check pi’s tool history to see whether it ran both commands, then run my script separately. I’d count a run as successful if pi did the checks I asked for and the program passed all three of mine. That way, skipping the tests wouldn’t earn pi a particularly good time.

I’d compare the success rates first, then the median times for the successful runs. If one setting was consistently slower, I could go back to the spans and see whether pi made more requests, waited longer for each response or spent more time between calls.

I’d be particularly interested in a fast run where pi reported that both checks passed and my script came back with `Expected <Hello, Grace>, got <Hello, Alvin>`. We’d both be right.
