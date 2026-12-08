# Video ingestion and editorial review

The video archive is source material, not automatically publishable policy content. This pipeline preserves provenance and timestamps while keeping source extraction separate from editorial approval.

## AI Class archive incorporation (2026-12-08)

The [archive inventory](../data/archive-video-inventory.json) and [archive editorial queue](../data/archive-editorial-review-queue.json) incorporate the retained AI Class source metadata without publishing full transcripts. These are separate from the initial two-channel inventory below: the VM archive covers the Larry Sharpe channel's videos, shorts, and streams, with an inclusive cutoff of 2017-07-12. Join inventories by exact video ID, not title; do not add their totals together.

The imported checkpoint was last checked on 2026-12-01; this is not a fresh YouTube availability check. Its 2,597 discovered IDs reconcile as follows:

| Transcript state | Videos |
| --- | ---: |
| available | 533 |
| needs_review | 247 |
| retry_exhausted | 1,777 |
| temporary_error | 10 |
| rate_limited | 1 |
| no_transcript | 9 |
| pending | 20 |

Scope is separate from transcript state: 2,577 are in scope, 18 precede the cutoff, and two have unknown dates. Failed attempts remain failures; this import does not retry or reset them.

The new queue contains all 780 captured transcripts, with exact source hashes, source URLs, upload dates where known, capture provenance, and explicit `not_publishable` status. The 247 `needs_review` captures remain separate from the 533 successful captures and have no approved passage index. Missing retrieval-method metadata for 27 captures remains null rather than being inferred. Even `available` means successfully captured, not fact-checked or approved policy.

The full source files and the 20,466 timestamped passages for the 533 successful captures are retained in the local archive, not Git. `source_artifact` paths are relative to that archive, not downloadable repository paths. Repository JSON contains metadata only; it does not expose the full transcripts, Studio originals, checkpoint database, raw errors, credentials, or browser profiles. The existing eight-video review batch and three published policy records are unchanged. New policy synthesis, recording/context checks, and Jerome's approval remain required before public policy expansion.

Validation reconciled the checkpoint database and status export by exact ID, checked every captured transcript's SHA-256 against its checkpoint, and matched passage counts and ID sets. Source checkpoint hashes in both JSON files identify the retained local evidence. See the campaign's local import report for storage and transfer receipts.

## Initial two-channel inventory

`data/video-inventory.json` inventories Larry's two initial own-channel sources:

- Larry Sharpe
- The Sharpe Way with Larry Sharpe

The first complete run found 480 public video entries: 368 on the Larry Sharpe channel and 112 on The Sharpe Way channel. Twenty-six normalized-title groups indicate likely reposts or closely duplicated programs; duplicate titles are retained because their video IDs and source URLs differ.

Flat channel inventory does not reliably expose publication dates. Do not invent dates. Enrich dates only from verified per-video metadata when a video enters editorial review.

## Environment

Install the optional ingestion tools separately from the dependency-free static-site build:

    python -m pip install -r requirements-ingestion.txt

The same commands can be run without changing the project environment through `uv`:

    uv run --with yt-dlp==2026.10.26 python scripts/inventory_youtube.py
    uv run --with youtube-transcript-api==1.2.5 python scripts/fetch_transcripts.py --from-file content/review-batches/initial-expansion.txt

## Workflow

1. Inventory configured channels:

       python scripts/inventory_youtube.py

   For reproducible offline rebuilding from prior yt-dlp JSONL output, provide one source per channel:

       python scripts/inventory_youtube.py \
         --from-jsonl CHANNEL_ID=channel.jsonl \
         --from-jsonl OTHER_CHANNEL_ID=other-channel.jsonl

2. Select an explicit editorial batch under `content/review-batches/`. Selection is not approval.

3. Enrich the selected videos with verified per-video metadata, including upload dates:

       python scripts/enrich_video_metadata.py

4. Fetch transcripts for that batch:

       python scripts/fetch_transcripts.py --from-file content/review-batches/initial-expansion.txt

   Transcript failures are written honestly to `data/transcript-failures.json`. Never create transcript text for an unavailable source.

5. Build timestamped passages:

       python scripts/build_video_passages.py

   Raw transcript files and the full passage index are local processing artifacts and are intentionally ignored by Git. The repository is public; do not publish full unreviewed transcripts or reconstruct a complete copyrighted program through passage output. Only approved, context-checked excerpts belong in published policy records.

6. Build the non-publishing review queue:

       python scripts/build_review_queue.py

7. Run all tests:

       python -m unittest discover -s tests -v

## Provenance and approval boundaries

- Every local passage retains video ID, channel ID, source title, start/end time, timestamp URL, language, and whether YouTube labels the transcript as auto-generated.
- Raw transcript passages are marked `unreviewed_source_passage`.
- Review-queue entries are marked `not_publishable`.
- Candidate topics are navigation aids, not policy interpretations.
- Before a policy record is created or published, review the recording, identify Larry's complete proposal in context, record material trade-offs and missing implementation details, and obtain Jerome's approval.
- Do not present auto-generated transcript text as a corrected quotation.

## Initial expansion batch

The first batch contains eight policy-rich videos covering transportation, housing, property tax, nuclear energy, non-tax infrastructure funding, state income tax, education reform, and homeschooling. All eight transcripts were available; the pipeline generated 75 timestamped passages. They remain pending source review and do not change the three-policy public snapshot.
