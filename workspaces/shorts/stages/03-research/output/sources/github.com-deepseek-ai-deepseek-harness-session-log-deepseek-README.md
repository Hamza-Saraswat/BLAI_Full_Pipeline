https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md

[Skip to content](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#start-of-content)

You signed in with another tab or window. [Reload](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md) to refresh your session.You signed out in another tab or window. [Reload](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md) to refresh your session.You switched accounts on another tab or window. [Reload](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md) to refresh your session.Dismiss alert

{{ message }}

## Collapse file tree

## Files

master

Search this repository(forward slash)` forward slash/`

/

# README.md

Copy path

Blame

More file actions

Blame

More file actions

## Latest commit

[![Dudu-0223](https://avatars.githubusercontent.com/u/290591114?v=4&size=40)](https://github.com/Dudu-0223)[Dudu-0223](https://github.com/deepseek-ai/deepseek-harness/commits?author=Dudu-0223)

[feat(llm): 在 DeepSeek 推理请求头中标记子代理和直接父会话 (](https://github.com/deepseek-ai/deepseek-harness/commit/93d9ded727b45b27b2e366706bb68508274b4c63) [#9298](https://github.com/deepseek-ai/deepseek-harness/discussions/9298) [)](https://github.com/deepseek-ai/deepseek-harness/commit/93d9ded727b45b27b2e366706bb68508274b4c63)

Open commit details

4 days agoNov 26, 2026

[93d9ded](https://github.com/deepseek-ai/deepseek-harness/commit/93d9ded727b45b27b2e366706bb68508274b4c63) · 4 days agoNov 26, 2026

## History

[History](https://github.com/deepseek-ai/deepseek-harness/commits/master/packages/session/session-log-deepseek/README.md)

Open commit details

[View commit history for this file.](https://github.com/deepseek-ai/deepseek-harness/commits/master/packages/session/session-log-deepseek/README.md) History

127 lines (80 loc) · 8.69 KB

/

# README.md

Copy path

Top

## File metadata and controls

- Preview

- Code

- Blame


127 lines (80 loc) · 8.69 KB

[Raw](https://github.com/deepseek-ai/deepseek-harness/raw/refs/heads/master/packages/session/session-log-deepseek/README.md)

Copy raw file

Download raw file

You must be signed in to make or propose changes

More edit options

Outline

Edit and raw actions

| description | Incremental canonical session-log upload for deployments enabling official DeepSeek request metadata. |
| kind | package-reference |

# @deepseek-ai/dsh-session-log-deepseek

[Permalink: @deepseek-ai/dsh-session-log-deepseek](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#deepseek-aidsh-session-log-deepseek)

English \| [中文](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.zh.md)

## Summary

[Permalink: Summary](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#summary)

Incremental canonical session-log upload for official DeepSeek LLM API requests. This function plugin injects `ctx.sessions` and `ctx.deepseekLlmApiExtensions`, then owns the `dsh_session_log` request field, the subagent request headers, and the durable `session-log-deepseek/delivery-accepted` event from which it derives the acceptance watermark. Set `enabled: false` when the official API must not receive a Session-log suffix; removing the plugin also stops the subagent headers.

## Table of Contents

[Permalink: Table of Contents](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#table-of-contents)

- [Configuration](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#configuration)
- [Request field](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#request-field)
- [Upload exclusions](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#upload-exclusions)
- [Acceptance and retry](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#acceptance-and-retry)
- [Subagent headers](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#subagent-headers)
- [Model Experience](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#model-experience)
- [Known Limitations and Deferred Work](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#known-limitations-and-deferred-work)
- [Dev Note](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#dev-note)

* * *

## Configuration

[Permalink: Configuration](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#configuration)

| Key | Default | Meaning |
| --- | --: | --- |
| `enabled` | `true` | Send the `dsh_session_log` contribution. Changes apply to the next request; `false` stops Session-log upload. |
| `maxBytes` | 8 MiB | Largest serialized `dsh_session_log` field, in UTF-8 bytes, that one request carries. |

Shipped profiles mount the plugin, so the default configuration registers the request field and appends the acceptance watermark; `enabled: false` stops the contribution. The Web switch can override bundle defaults through the active profile; home patches and command-line overlays retain precedence and reject conflicting form writes.

The Web **Settings → General → Data management → Upload session log when using the official model API** switch persists `enabled` through the Host configuration. In-flight requests keep their prepared payload. Re-enabling resumes the unaccepted suffix, including events recorded while disabled. OpenTelemetry feedback uploads have a separate setting.

## Request field

[Permalink: Request field](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#request-field)

For a request carrying a live `sessionId`, the plugin folds the greatest accepted watermark for that exact Session format generation, snapshots `Session.events`, and sends the longest contiguous run after the watermark that fits `maxBytes`. A process-local fold scans each event once and consumes later appends incrementally; restart and HMR rebuild it from the durable log. The version-1 field contains `sessionFormatVersion`, a raw session header (`seedLength` is present only for a seeded Session), numeric `afterSeq` and `throughSeq`, and every complete canonical event translated to raw-number envelope fields. Forked sessions ignore inherited parent watermarks because both the recorded Session id and format generation must match the request source. Surface events require `surfaceOp`, with numeric `startSeq` and `endSeq` for replacements; only system, user, and tool events may carry `sourceEventSeqs`. Assistant provider metadata stays in the embedded stream, and log-only events carry neither metadata field.

`maxBytes` bounds the complete serialized field in UTF-8 bytes, including the header and numeric envelope fields. A backlog above the limit drains across consecutive accepted requests, each continuing after the previous `throughSeq`. When the first pending event alone exceeds the limit, the request omits `dsh_session_log`, the plugin logs one warning per blocking event, and the watermark stays before that event until `maxBytes` admits it. An event too large for the runtime to serialize at all is handled the same way, and no `maxBytes` value admits it.

## Upload exclusions

[Permalink: Upload exclusions](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#upload-exclusions)

Plugins can register synchronous, side-effect-free predicates with `ctx.sessionLogDeepSeek.registerExclusion()`. A predicate receives the live `sessionId` and optional request `purpose`; `true` skips this request's log field and acceptance callback. Any matching predicate excludes the upload. With no matching predicates, normal eligibility applies. A throwing predicate omits this log contribution, and the request-extension registry reports its first preparation failure; the model request continues with other prepared fields.

```
import type { Context } from '@deepseek-ai/cordis'
import type {} from '@deepseek-ai/dsh-session-log-deepseek'

export function apply(ctx: Context): void {
  ctx.inject(['sessionLogDeepSeek'], (child) => {
    child.sessionLogDeepSeek.registerExclusion(request => request.purpose === 'private-operation')
  })
}
```

Registration belongs to the calling plugin and returns an effect disposer. Disposing that registration or unloading its caller removes only that rule. Exclusions run before reading the Session log; other request extensions remain eligible. Prepared in-flight contributions retain their payload and acceptance callback.

## Acceptance and retry

[Permalink: Acceptance and retry](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#acceptance-and-retry)

The DeepSeek adapter calls the prepared contribution's `accept()` after HTTP 2xx, before it consumes the SSE body. Acceptance appends `session-log-deepseek/delivery-accepted` with the uploaded `throughSeq` and `sessionFormatVersion`; a record that omits the format field denotes v0. The next request uploads that event as part of its new suffix. Transport failures, non-2xx failures, and requests that the DeepSeek adapter sends without extension fields after they fail to serialize append no acceptance record, so later requests resend the uncertain range. Concurrent deliveries may be accepted out of order; folding the maximum matching `throughSeq` prevents cursor regression.

A crash after server acceptance but before the watermark reaches persistence can replay an accepted range after restart. This is the at-least-once failure direction: uncertainty creates duplicates, never a skipped sequence. The ordinary session checkpoint policy persists the watermark at the next semantic checkpoint; this plugin performs no independent I/O.

Direct requests without a live Session omit `dsh_session_log`. Normal agent, compaction, session-title, and Auto review calls carry their live Session id and use the same upload eligibility.

## Subagent headers

[Permalink: Subagent headers](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#subagent-headers)

The plugin registers `x-deepseek-harness-session-type` and `x-deepseek-harness-subagent-parent-session-id` through `ctx.deepseekLlmApiExtensions.registerHeader()`. When the request's live Session has `origin: subagent`, the first header is `subagent` and the second is the recorded `parentSession`, the subagent's direct creator, which need not be live. Root, forked, and side Sessions, direct requests, and stale Session ids send neither header. The registry omits a parent id that HTTP cannot carry verbatim and keeps the type header. `enabled` controls only the log field, so both headers are sent while upload is disabled. The [DeepSeek wire reference](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/deepseek-llm-api-wire-extensions.md) lists them with the other request headers.

## Model Experience

[Permalink: Model Experience](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#model-experience)

### Session-log metadata

[Permalink: Session-log metadata](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#session-log-metadata)

#### What the model sees

[Permalink: What the model sees](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#what-the-model-sees)

Nothing. `dsh_session_log` is a sibling of the DeepSeek request's model-input fields and is not inserted into `messages`, the system prompt, or tool schemas.

#### Token effect

[Permalink: Token effect](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#token-effect)

Zero model-input tokens; the field only increases HTTP request bytes, bounded by `maxBytes`.

#### KV Cache effect

[Permalink: KV Cache effect](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#kv-cache-effect)

None; the model-visible request prefix remains unchanged.

### Subagent headers

[Permalink: Subagent headers](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#subagent-headers-1)

#### What the model sees

[Permalink: What the model sees](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#what-the-model-sees-1)

Nothing. The headers are HTTP request metadata outside the request body.

#### Token effect

[Permalink: Token effect](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#token-effect-1)

Zero model-input tokens.

#### KV Cache effect

[Permalink: KV Cache effect](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#kv-cache-effect-1)

None; the model-visible request prefix remains unchanged.

## Known Limitations and Deferred Work

[Permalink: Known Limitations and Deferred Work](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#known-limitations-and-deferred-work)

- **Crash-window duplicates** -- a 2xx followed by process loss before the acceptance watermark persists causes conservative replay on resume.
- **No live Session means no field** -- direct or stale-session calls have no canonical log to snapshot; explicit absence semantics remain deferred.
- **An oversized event stalls upload** -- an event whose field alone exceeds `maxBytes` is not sent, and later events wait behind it until the limit increases; an event too large to serialize at all stays blocked.
- **Provider rejection fails the request** -- a provider that rejects the request because of this field fails the model request and leaves the cursor unchanged instead of truncating the log.
- **Out-of-process subagents carry no subagent headers** -- a `dsh-subagent-dsh-sdk` child runs a fresh Session in its own process without `origin: subagent`, so its requests omit both headers.

### Dev Note

[Permalink: Dev Note](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/session/session-log-deepseek/README.md#dev-note)

Working context for maintainers -- click to expand

None.

You can’t perform that action at this time.