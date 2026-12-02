# Software Requirements Specification: Deterministic Record/Replay for Agent Runs
 
Working package name: `agentreel` (verify availability with `npm view agentreel`; fall back to a scoped name such as `@yourname/agentreel`)
Version: 0.1 (draft) | Author: Vasudev Kishor | Standard: IEEE 830 style
 
## 1. Introduction
 
### 1.1 Purpose
This document specifies the requirements for an open-source TypeScript library that records every non-deterministic interaction of an LLM agent run (model calls, tool calls, time, randomness), then replays that run offline with exact reproduction. It also supports diffing two runs and forking a run from any step.
 
### 1.2 Problem statement
Agent runs are hard to debug and test because they are non-deterministic and expensive. A failure seen once cannot be reproduced, regression tests need live (paid, flaky) model calls, and comparing two runs after a prompt change is manual. Existing tools either observe runs (Langfuse, OpenTelemetry) or replay raw HTTP only (Polly.js). None gives step-level agent replay with diff and fork.
 
### 1.3 Scope
In scope: a Node.js/TypeScript library and a small CLI that (a) records a run into a trace file, (b) replays it deterministically, (c) diffs two traces, (d) forks a trace at step N and continues live. Out of scope for v1: a hosted dashboard, Python support, distributed multi-process agents, and recording of browser/GUI actions.
 
### 1.4 Definitions
- **Run**: one execution of an agent from first input to final output.
- **Step**: one recorded interaction (an LLM call, a tool call, a clock read, or a random read).
- **Trace**: the ordered, serialized list of steps for one run.
- **Record mode**: live execution, steps are captured.
- **Replay mode**: no live calls, recorded outputs are returned in order.
- **Fork**: replay steps 1..N from a trace, then switch to live execution.
### 1.5 Intended users
Developers building agents (with the Anthropic SDK, OpenAI SDK, Vercel AI SDK, LangChain.js, or hand-written loops) who need reproducible debugging and cheap, offline regression tests.
 
## 2. Overall description
 
### 2.1 Product perspective
A standalone library with zero required runtime dependencies for the core. It sits between the agent code and the outside world by wrapping the SDK client, tool functions, and global sources of non-determinism. It does not replace an agent framework.
 
### 2.2 Product functions (summary)
1. Record a run to a trace.
2. Replay a trace with identical outputs and no network.
3. Detect divergence when the agent's behavior differs from the trace.
4. Diff two traces.
5. Fork a trace at step N.
6. Redact secrets before saving.
7. Provide a test helper for Vitest/Jest.
### 2.3 Operating environment
Node.js 20 or later, ESM and CommonJS builds, TypeScript 5.x. Works on Linux, macOS, Windows.
 
### 2.4 Constraints
- Determinism holds only for code whose non-determinism passes through the library's interception points (see 3.2).
- Trace files may contain sensitive data, so redaction must be on by default for known secret patterns.
- Core must have no network access of its own.
### 2.5 Assumptions
- The agent is single-process and its control flow depends only on recorded values.
- Tool functions are either pure or wrapped by the library.
## 3. Functional requirements
 
Priorities: **M** = must (v0.1), **S** = should (v0.2), **C** = could (later).
 
### 3.1 Recording
- **FR-1 (M)** The system shall provide `record(name, fn)` that runs `fn` with interception active and writes a trace on completion or failure.
- **FR-2 (M)** The system shall capture, per LLM call: provider, model, request payload, response payload, streaming chunks if streamed, token usage, latency, and error if any.
- **FR-3 (M)** The system shall capture, per tool call: tool name, arguments, result or error, and latency.
- **FR-4 (M)** The system shall capture `Date.now()` / `new Date()` reads and `Math.random()` / `crypto.randomUUID()` / `crypto.getRandomValues()` results made during the run.
- **FR-5 (M)** Each step shall have a monotonically increasing index, a type, a stable content hash of its inputs, and a timestamp.
- **FR-6 (M)** The trace shall be written as newline-delimited JSON (JSONL) so partial traces survive a crash.
- **FR-7 (S)** The system shall capture the agent's declared metadata (git commit, prompt version, environment label) in the trace header.
### 3.2 Interception
- **FR-8 (M)** The system shall provide a client wrapper `wrapClient(client)` for the Anthropic and OpenAI SDKs that intercepts `messages.create` and `chat.completions.create`, including streaming.
- **FR-9 (M)** The system shall provide `tool(name, fn)` to wrap tool functions.
- **FR-10 (M)** The system shall provide a clock and RNG that can be installed globally (`installGlobals()`) or injected explicitly (`ctx.now()`, `ctx.random()`).
- **FR-11 (S)** The system shall provide a generic `intercept(name, fn)` wrapper for any async function (for example a database or HTTP call).
- **FR-12 (S)** The system shall provide an adapter for the Vercel AI SDK and LangChain.js.
- **FR-13 (C)** The system shall provide an HTTP-level fallback interceptor (undici/fetch) for unsupported SDKs.
### 3.3 Replay
- **FR-14 (M)** The system shall provide `replay(trace, fn)` that runs `fn` and answers every intercepted call from the trace without network or side effects.
- **FR-15 (M)** In replay, outputs shall be byte-identical to the recorded outputs, including streamed chunk order and chunk boundaries.
- **FR-16 (M)** In replay, recorded errors shall be re-thrown as the same error class and message.
- **FR-17 (M)** The system shall match calls by step order and verify the input hash. On mismatch it shall raise a `DivergenceError` that reports the step index, expected hash, actual hash, and a readable input diff.
- **FR-18 (S)** The system shall support a lenient mode that matches by hash instead of by order, for agents with parallel tool calls.
- **FR-19 (S)** The system shall support replay speed options: instant (default) or real-time latency simulation.
### 3.4 Diff
- **FR-20 (M)** The system shall provide `diff(traceA, traceB)` returning the first divergent step and a structured list of changes (added, removed, changed steps).
- **FR-21 (M)** The CLI shall print the diff as a readable, colorized summary, and as JSON with `--json`.
- **FR-22 (S)** The diff shall report aggregate deltas: total tokens, total cost estimate, total latency, number of tool calls.
- **FR-23 (C)** The diff shall support semantic comparison of LLM text via a user-supplied comparator.
### 3.5 Fork
- **FR-24 (M)** The system shall provide `fork(trace, { at: N }, fn)` that replays steps 1..N-1 from the trace and executes step N onward live, recording a new trace that references its parent.
- **FR-25 (S)** The fork shall allow overriding the recorded output of step N (for example, editing a tool result) to test "what if" scenarios.
- **FR-26 (S)** The fork shall allow overriding the request of step N (for example, a changed prompt).
### 3.6 Redaction and storage
- **FR-27 (M)** The system shall redact configured keys and built-in secret patterns (API keys, bearer tokens, emails optionally) before writing a trace.
- **FR-28 (M)** Redaction shall be deterministic and applied identically to the hash computation, so replay still matches.
- **FR-29 (S)** The system shall support pluggable storage (file system by default; in-memory for tests).
- **FR-30 (S)** The system shall support compressed traces (`.jsonl.gz`).
### 3.7 CLI
- **FR-31 (M)** `agentreel inspect <trace>` shall print a step timeline with type, name, latency, and tokens.
- **FR-32 (M)** `agentreel diff <a> <b>` and `agentreel replay <trace> -- <command>` shall be provided.
- **FR-33 (S)** `agentreel fork <trace> --at N -- <command>` shall be provided.
- **FR-34 (S)** `agentreel validate <trace>` shall check format version and integrity.
### 3.8 Test integration
- **FR-35 (M)** The system shall provide a Vitest/Jest helper `withCassette("name", async () => {...})` that records on first run and replays afterwards, storing traces next to the test file.
- **FR-36 (S)** The helper shall support an environment variable `AGENTREEL_MODE=record|replay|auto|off`, and fail in CI if a trace is missing when mode is replay.
## 4. Non-functional requirements
 
### 4.1 Correctness and determinism
- **NFR-1** Replaying the same trace 100 times shall produce identical outputs (verified by hashing all intercepted return values).
- **NFR-2** The trace format shall carry a `formatVersion`, and a newer library version shall read all older formats.
### 4.2 Performance
- **NFR-3** Recording overhead shall be under 5 ms per intercepted call, excluding serialization of payloads larger than 1 MB.
- **NFR-4** Replay of a 1,000-step trace shall complete in under 1 second in instant mode.
- **NFR-5** Traces shall be streamed to disk, so memory use does not grow with run length.
### 4.3 Security and privacy
- **NFR-6** Redaction shall be enabled by default; disabling it requires an explicit option.
- **NFR-7** The library shall make no network calls of its own and collect no telemetry.
- **NFR-8** Dependencies: core has zero runtime dependencies; optional adapters use peer dependencies.
### 4.4 Usability
- **NFR-9** A first recording shall require at most 5 lines of code added to an existing agent.
- **NFR-10** Error messages shall name the step, the expected and actual values, and a suggested fix.
### 4.5 Compatibility
- **NFR-11** Ship ESM and CJS with bundled `.d.ts` types; Node 20+ supported and tested in CI on Node 20 and 22.
### 4.6 Maintainability and quality
- **NFR-12** Line coverage of at least 85 percent on the core, with a property-based test for record then replay equivalence.
- **NFR-13** Semantic versioning, a CHANGELOG, and a published trace format specification.
## 5. System architecture
 
### 5.1 Components
1. **Context manager**: uses `AsyncLocalStorage` to hold the active session (mode, trace writer or reader, step counter) so interception works across async boundaries.
2. **Interceptors**: client wrappers, tool wrapper, clock, RNG, generic wrapper. Each calls `session.step(type, name, input, liveFn)`.
3. **Session engine**: the core. In record mode it calls `liveFn`, stores the result, and returns it. In replay mode it reads the next step, verifies the hash, and returns the stored result. In fork mode it replays up to N and then records live.
4. **Trace store**: JSONL writer and reader with a header line and one line per step.
5. **Canonicalizer and hasher**: stable JSON serialization (sorted keys, normalized numbers), redaction, then SHA-256 of the input.
6. **Differ**: aligns two traces step by step and reports changes.
7. **CLI**: thin layer over the library.
8. **Test helpers**: cassette wrapper for Vitest/Jest.
### 5.2 Core flow
`step(type, name, input, liveFn)`: canonicalize and hash input, then by mode: record calls `liveFn` and appends the step; replay loads step `i`, checks type, name, and hash, then returns the output or rethrows the stored error; fork behaves as replay until the fork point and as record after.
 
### 5.3 Trace format (v1)
Line 1 is the header:
 
```json
{ "formatVersion": 1, "id": "...", "createdAt": "...", "parent": null, "meta": {} }
```
 
Each following line is a step:
 
```json
{ "i": 0, "type": "llm", "name": "anthropic.messages.create", "inputHash": "sha256:...", "input": {}, "output": {}, "error": null, "chunks": [], "latencyMs": 812, "usage": { "in": 120, "out": 340 } }
```
 
`type` is one of `llm`, `tool`, `clock`, `random`.
 
### 5.4 Key design decisions
- **Order-based matching with hash verification** by default, since it gives the strongest determinism guarantee and the clearest divergence errors.
- **Stream replay** stores chunk payloads and boundaries, then re-emits them in order with no timing.
- **Parallel calls** get a logical call ID derived from the parent step and call order, to support lenient mode.
- **No monkey-patching by default**: explicit wrappers first, global installs optional, to avoid surprising behavior.
## 6. Public API (draft)
 
```ts
import { record, replay, fork, diff, wrapClient, tool } from "agentreel";
 
const client = wrapClient(new Anthropic());
const search = tool("search", async (q: string) => { /* ... */ });
 
await record("checkout-bug", async () => runAgent(client, search));   // writes traces/checkout-bug.jsonl
await replay("traces/checkout-bug.jsonl", async () => runAgent(client, search));
await fork("traces/checkout-bug.jsonl", { at: 7 }, async () => runAgent(client, search));
const d = await diff("traces/a.jsonl", "traces/b.jsonl");
```
 
## 7. Implementation steps
 
### Phase 0: Setup (day 1-2)
1. Create the repo, `npm init`, TypeScript, `tsup` for ESM/CJS builds, Vitest, ESLint, Prettier.
2. Add GitHub Actions for lint, test, and build on Node 20 and 22.
3. Verify the package name on npm and reserve it by publishing `0.0.1` as a placeholder if needed.
### Phase 1: Core engine (week 1)
4. Implement the canonicalizer, redactor, and hasher with unit tests.
5. Implement the JSONL trace writer and reader with the header and format version.
6. Implement `AsyncLocalStorage` session context and the `step()` engine for record and replay modes.
7. Implement `DivergenceError` with a readable input diff.
8. Test: a toy "agent" with a fake LLM and fake tool; record then replay and assert identical results.
### Phase 2: Interceptors (week 2)
9. Implement `tool()` and the clock and RNG interceptors.
10. Implement `wrapClient` for the Anthropic SDK, non-streaming first, then streaming with chunk capture.
11. Add the OpenAI SDK wrapper.
12. Test with a real small agent loop (tool-calling) recorded once against the live API, committed as a fixture trace.
### Phase 3: Diff and fork (week 3)
13. Implement `diff()` with step alignment and the aggregate deltas.
14. Implement `fork()` with parent references, then output and request overrides.
15. Build the CLI: `inspect`, `diff`, `replay`, `fork`, `validate`.
### Phase 4: Testing helpers and hardening (week 4)
16. Implement `withCassette` for Vitest/Jest with the mode environment variable.
17. Add property-based tests (fast-check) for record-then-replay equivalence on random call sequences.
18. Handle edge cases: parallel calls (lenient mode), aborted runs, partial traces, large payloads, errors.
19. Benchmark against NFR-3 and NFR-4.
### Phase 5: Documentation and release (week 5)
20. Write the README: problem, 5-line quick start, API reference, a worked debugging example with a GIF of the CLI.
21. Write `docs/trace-format.md` and a CONTRIBUTING file; add the MIT license.
22. Set `package.json`: `exports` map (import and require), `types`, `files` (`dist`, README, LICENSE), `bin`, `engines`, `keywords`, `repository`, `sideEffects: false`.
23. Run `npm pack --dry-run` and install the tarball in a fresh project to test it.
24. Enable 2FA on npm, run `npm login`, then `npm publish --access public` (add `--provenance` when publishing from GitHub Actions).
25. Tag the release, publish a short launch post, and share it on Hacker News, Reddit r/node, and agent communities.
### Phase 6: After v0.1
26. Vercel AI SDK and LangChain.js adapters, HTTP fallback interceptor, semantic diff comparator, compressed traces.
27. A small static HTML trace viewer (no server) as the first step toward a product.
## 8. Verification and acceptance criteria
 
| ID | Criterion | Method |
|---|---|---|
| AC-1 | Record then replay yields identical outputs for 100 random runs | Property test |
| AC-2 | A changed prompt in replay raises `DivergenceError` at the correct step | Unit test |
| AC-3 | Streaming replay reproduces the exact chunk sequence | Unit test |
| AC-4 | Diff of two runs identifies the first divergent step | Unit test on fixtures |
| AC-5 | Fork at step N makes no live calls before N and live calls after | Test with call counters |
| AC-6 | No API keys appear in a saved trace | Test with seeded secrets |
| AC-7 | `npm pack` tarball installs and runs the quick start in a clean project | CI smoke test |
| AC-8 | Replay of 1,000 steps in under 1 second | Benchmark |
 
## 9. Risks and mitigations
 
| Risk | Impact | Mitigation |
|---|---|---|
| Hidden non-determinism (object key order, Map iteration, concurrency) | Replay diverges | Canonical hashing, lenient mode, clear divergence reports |
| SDK internals change between versions | Wrappers break | Wrap at the public method level; pin tested SDK ranges as peer dependencies; CI matrix |
| Traces leak secrets | Security incident | Redaction on by default, tests with seeded secrets, warning in README |
| Streaming edge cases | Wrong chunks on replay | Store chunk boundaries; dedicated streaming tests |
| Someone ships the same idea first | Lower impact | Ship the Anthropic and OpenAI wrappers with diff and fork early; re-check npm before launch |
| Scope creep | Never ships | Hold to the Must items for v0.1 |
 
## 10. Future work
Python port sharing the trace format, a hosted trace viewer and team sharing, CI integration that fails a pull request when agent behavior changes, trace minimization (shrink a failing trace to the smallest reproduction), and OpenTelemetry export.
 
