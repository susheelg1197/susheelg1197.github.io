---
layout: post
title: "Five checks before you trust your AI gateway's limits"
description: "Short tests that show whether an AI gateway really enforces its token limits."
date: 2026-12-27 02:00:00 -0500
---
*December 27, 2026. The new-api, Bifrost, mcp-context-forge, axonhub and LiteLLM #61081 reports linked below were filed from this author's GitHub account. All five are open.*

Set a limit of 10 requests, send 11 one after another, and the last is refused. In a test of new-api's Redis limiter, 50 requests sent together all got through a limit of 10. Its in-memory limiter let in exactly 10 ([details](https://github.com/QuantumNous/new-api/pull/8813)).

The Redis version counted a request only after it succeeded. AI requests can run for minutes, and their token cost isn't known until the end, so the same gap can appear elsewhere.

## Setup

Use a test gateway, with retries, caching and active health checks off. Point it at this fake model server, which logs what arrives:

```python
import json, sys, threading, time, uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
port, delay, status = int(sys.argv[1]), float(sys.argv[2]), int(sys.argv[3])
lock, count, total = threading.Lock(), 0, 0
class Model(BaseHTTPRequestHandler):
    def do_POST(self):
        global count, total
        req = json.loads(self.rfile.read(int(self.headers["Content-Length"])))
        out = req.get("max_tokens") or req.get("max_completion_tokens") or 500
        with lock:
            count, total = count + 1, total + (10 + out if status == 200 else 0)
            print(f"{time.time():.2f} requests={count} tokens={total}", flush=True)
        time.sleep(delay)
        body = json.dumps({"id": str(uuid.uuid4()), "object": "chat.completion", "created": 0, "model": "mock",
            "choices": [{"index": 0, "finish_reason": "stop", "message": {"role": "assistant", "content": "ok"}}],
            "usage": {"prompt_tokens": 10, "completion_tokens": out, "total_tokens": 10 + out}}).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)
    def log_message(self, *args): pass
ThreadingHTTPServer.request_queue_size = 128
ThreadingHTTPServer(("127.0.0.1", port), Model).serve_forever()
```

Save it as `mock.py` and run `python3 mock.py 9001 1 200`: port, seconds per answer, status code. Give your test key 1,000 tokens a minute and no lower request limit. In bash or zsh:

```bash
GW=http://localhost:4000 KEY=your-test-key MODEL=mock
ask() { curl -s -o /dev/null -w '%{http_code}\n' "$GW/v1/chat/completions" \
  -H "Authorization: Bearer $KEY" -H 'Content-Type: application/json' \
  -d "{\"model\":\"$MODEL\",\"messages\":[{\"role\":\"user\",\"content\":\"hi\"}]${1:+,\"max_tokens\":$1}}"; }
```

`MODEL` must be a name your gateway accepts. "Stand-in" below means a toy gateway, set up once to fail each check and once to pass. The commands were also run on local copies of LiteLLM 1.115.1 and Bifrost 2.9.2. Results depend on version and configuration, so run them on yours.

## 1. Send a burst, then the same requests one at a time

```bash
(for i in $(seq 40); do ask 90 & done; wait) | sort | uniq -c
sleep 65
for i in $(seq 40); do ask 90; done | sort | uniq -c
```

Each answer costs 100 tokens, so about 10 should succeed both times.

- **Pass:** about 10 and 10.
- **Fail:** many more in the burst. The stand-in gave 40 and 10.
- **Fair exception:** some gateways document this. Cloudflare [says](https://developers.cloudflare.com/ai-gateway/features/spend-limits) a burst can briefly exceed its spend limits. A Bifrost contributor [calls](https://github.com/maximhq/bifrost/issues/7870#issuecomment-5966146237) a small budget overshoot an accepted price for speed.

## 2. Repeat the burst without `max_tokens`

A gateway can fix check 1 by holding an estimate of each request's tokens on arrival. Without `max_tokens`, it has to guess. Wait a minute, then:

```bash
(for i in $(seq 40); do ask & done; wait) | sort | uniq -c
```

The mock now uses 510 tokens per answer, or fewer if the gateway adds its own `max_tokens`. So judge by the token total on the mock's last line.

- **Pass:** the total stays near 1,000 or below.
- **Fail:** it goes far over. A stand-in that held only the prompt's tokens let in all 40, or 20,400 tokens.
- **Fair exception:** zero successes can be correct. LiteLLM's budgets [hold 16,384 output tokens](https://docs.litellm.ai/docs/proxy/budget_reservation) or less when no cap is sent.

## 3. Make answers outlast the window

In a [test of unreleased Bifrost code](https://github.com/maximhq/bifrost/issues/11685), requests that took 90 seconds under a one-minute limit were never counted, and all 20 were admitted. Release 2.9.2 does count them.

Raise client and gateway timeouts above 90 seconds. Restart the mock with `python3 mock.py 9001 90 200`, then:

```bash
(for i in $(seq 20); do ask 490 & sleep 10; done; wait) | sort | uniq -c
```

This takes about five minutes. Repeat with 5-second answers.

- **Pass:** some requests are refused in both runs. Go by refusals: a usage log can list long answers that the limit never counted.
- **Fail:** only the short run sees refusals. The stand-in admitted 8 of 20 short requests and all 20 long ones.
- **Fair exception:** charging a long request to the minute it started in is reasonable for billing.

## 4. Compare the gateway's count with the server's

Restart the 1-second mock and rerun check 1 with an unused key. Then compare the mock's token total with that key's total usage in the gateway's dashboard, API or database, not with a counter that resets every minute.

- **Pass:** the totals match.
- **Fail:** the gateway shows less. The stand-in served 8,000 tokens, recorded none, and never enforced its limit.
- **Fair exception:** many systems write usage in batches. Wait for the next write before comparing.

In [mcp-context-forge](https://github.com/IBM/mcp-context-forge/issues/8046), tested with a pending change that turns on API token limits, one component cancelled another before it could write the usage row. Eight requests in a row passed a limit of five an hour.

## 5. Watch a failing server come back

When a provider answers 429, many gateways rest that server, then try again. What matters is how many requests go back at once. Skip this check if yours has no such cooldown.

Run a healthy mock on port 9001, and a failing one with `python3 mock.py 9002 1 429 | tee bad.log`. Put both behind one model name with a 5-second cooldown, and raise your key's limit out of the way.

```bash
(for i in $(seq 600); do ask 90 & sleep 0.05; done; wait) | sort | uniq -c
awk '$1-last>2 {if(n) print n; n=0} {n++; last=$1} END {print n}' bad.log
```

The second command prints how many requests the failing server got each time it returned. Ignore the first number, which comes before any cooldown. A single number means the server was never rested.

- **Pass:** one or a few per return. The stand-in gave 1 each time when it sent a single test request first.
- **Fail:** a burst every time. Without the test request, it gave 7 to 11.
- **Fair exception:** at low traffic this hardly matters.

LiteLLM, with default settings, two workers and Redis, also sent 7 to 11 per return in [one test](https://github.com/BerriAI/litellm/pull/61081). A proposed fix sends one. Its optional `dynamic_queue` setting also sends one at a time after a 429, but keeps the others waiting for that server. Hystrix [let a single request through](https://github.com/Netflix/Hystrix/wiki/How-it-Works) to test a recovering service.

## If a check fails

If you need a hard cap, look for a setting that reserves tokens on arrival. The check and the reservation must be one atomic step. When a [test on axonhub's code](https://github.com/looplj/axonhub/issues/3311) added it as a separate step, a burst still got 11 to 32 requests through where 10 should fit.

## Earlier work, and limits of these checks

- The [Awesome AI Gateway handbook](https://github.com/cuihuan/awesome-ai-gateway/blob/main/docs/virtual-keys-metering.md), chapter 7, already suggests the burst test and comparing usage records.
- Sai Kiran Kalidindi's [Hardcap](https://dev.to/saikirankalidindi/your-llm-gateways-token-budget-is-a-suggestion-1jkb) measured overspending under concurrency and, against a real provider, found reasoning tokens going uncounted.
- LiteLLM [added token reservation](https://github.com/BerriAI/litellm/pull/27001) for key, team and user limits in May.
- Sajjad Khan [cataloged 63 budget overruns](https://arxiv.org/abs/2606.04056) in agent frameworks.

The project results above come from test setups on specific December versions, not production traffic. These checks don't cover streaming, cancelled requests or several gateway copies.
