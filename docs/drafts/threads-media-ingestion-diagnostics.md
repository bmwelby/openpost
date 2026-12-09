# Bug report draft: Threads carousel rejection (1/2207052) loses media item and operation diagnostic context

**Status:** Draft for upstream getopenpost/openpost issue submission. No implementation or deterministic reproduction yet.

## Description

A scheduled 15-JPEG Threads carousel failed in production after upgrading to core OpenPost. The delivery report states:

> Threads rejected this post. Edit the text, media or destination settings, then publish again.

Retained diagnostic: HTTP 400, `provider_rejected:meta:rejected:1:subcode:2207052`. Generic editing advice does not distinguish a media retrieval/preparation failure from invalid content or settings.

## Environment

- Self-hosted on Railway, reported upstream base revision `001b4e337c575ac4e8ff066f5920e3acb6a00974` plus a deployment-specific scoped media-read extension.
- Public HTTPS media-serving endpoint; 15 JPEG attachments in one carousel.
- Scheduled 9 December 2026, 09:00 UTC.

## Observed production evidence

| UTC | Event |
| --- | --- |
| 09:00:00.009 | Publication worker starts |
| 09:00:00.059 | Publication processing starts |
| 09:00:02–09:00:29 | Six distinct JPEG requests return HTTP 200 (approximately 289–335 KB each) |
| 09:00:39.330 | HTTP 400 rejection recorded, code 1, subcode 2207052 |
| 09:00:39.452 | Worker completes |

Delivery history records media-upload-started events for all 15 attachments but does not identify provider-side progress or the affected attachment. A subsequent publication retrieved those same six assets and at least three additional assets with HTTP 200 from the same endpoint; its worker completed without a recorded failure in the inspected window. This does not independently establish successful publication to that destination.

The logs are consistent with sequential carousel construction but do not establish the precise failing operation or item, or provider ingestion success for the six fetched images. The seventh image is a hypothesis, not a finding. The raw Meta response was not retained. The operator subsequently reported that a retried publication was initialised and succeeded on 9 December 2026. Exact retry revision, attachment identity, delivery receipt and provider operation sequence have not yet been independently verified. If the retry preserved all content and media, this supports intermittent retrieval or processing rather than inherently invalid content; it does not prove the underlying cause or that automatic retry of this provider response is safe.

## Related evidence

[Postiz issue #1364](https://github.com/gitroomhq/postiz-app/issues/1364) independently reports Threads image creation failing with the same code/subcode. Its captured response explicitly says `is_transient: false` and describes a media download failure (unable to fetch the supplied URI). That is not our own captured response and does not prove our incident has the same cause. It is a reason not to assume the error is transient or implement unconditional automatic retries.

## Source investigation

- [Threads carousel creation](https://github.com/getopenpost/openpost/blob/001b4e337c575ac4e8ff066f5920e3acb6a00974/apps/server/internal/platform/threads.go#L220-L310): sequential child creation and readiness checks; errors already wrap a one-based carousel index, but creation and readiness use the same wrapper.
- [Container operations](https://github.com/getopenpost/openpost/blob/001b4e337c575ac4e8ff066f5920e3acb6a00974/apps/server/internal/platform/threads.go#L731-L778): existing narrowly scoped propagation retries for specific parent creation and publish rejections.
- [Meta classifier](https://github.com/getopenpost/openpost/blob/001b4e337c575ac4e8ff066f5920e3acb6a00974/apps/server/internal/platform/errors.go#L201-L256): Instagram's `9004/2207052` is explicitly mapped; Threads `1/2207052` falls through to generic code-1 rejection.
- [Publisher failures](https://github.com/getopenpost/openpost/blob/001b4e337c575ac4e8ff066f5920e3acb6a00974/apps/server/internal/services/publisher/failures.go): retained diagnostics do not carry the existing carousel index or exact operation.

## Proposed contribution

1. Preserve bounded structured provider operation (child creation/readiness, parent creation/readiness, final publish), item index/count and internal media reference where applicable, alongside provider code/subcode/trace ID.
2. Distinguish local media preparation from provider-confirmed readiness. Do not infer ingestion success from HTTP retrieval or local upload-started events.
3. Investigate specific Threads `1/2207052` classification and actionable guidance for media retrieval/URI problems, rather than generic edit advice. Preserve provider transient/non-transient distinctions.
4. Investigate bounded retries only for demonstrably safe, recoverable media-creation rejections using the existing propagation helper where appropriate; preserve successful children during the same attempt. No automatic retry of non-transient errors merely because the subcode matches, blanket code-1 retry, or ambiguous final publish replay.
5. Add deterministic mocked-provider regression tests for partial carousel preparation, failure-stage/index retention, non-transient rejection, any justified retry success/exhaustion, unrelated permanent failures and ambiguous final writes.

Do not expose raw provider bodies, credentials, signed URLs or private media through logs or delivery projection. Public report intentionally omits private deployment URLs, account/media identifiers and incident trace ID.

## Reproduction and limitations

One failed attempt observed in production, followed by an operator-reported successful retry. Diagnostic deficiency is the initial contribution target; the underlying cause, reproducibility and recovery policy remain open. Prioritise actionable media-specific classification and stage/item context, and safe operator-initiated recovery; do not infer automatic retry eligibility from the successful manual retry. The deployment-specific scoped media-read extension has not been ruled out as a contributor. No source fix or production change is claimed.

## AI assistance disclosure

OpenAI ChatGPT assisted substantively with production log analysis, source inspection and preparation of this report. Observations, source-derived findings and hypotheses are distinguished. No independent human verification of proposed engineering changes or tests is claimed.
