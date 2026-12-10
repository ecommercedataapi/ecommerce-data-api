# Product video: from a chosen product to a video

Use this after product research, when the user wants a short video for a
product they picked: a listing video, an ad creative, or a social post.

## Recipe

1. **Get the product image.** Reuse the main image from data already fetched
   (for example the image field of an Amazon product detail). If none is
   available, fetch the product detail once. Never invent an image URL. The
   URL must be public HTTPS; a clean product shot on a plain background works
   best.
2. **Write the prompt** in English from facts already in hand: what the product
   is, one or two selling points from the listing or reviews, a camera move and
   a scene. Example: "Close-up of a stainless steel insulated tumbler on a
   kitchen counter, condensation on the outside, camera slowly orbits, warm
   morning light." Do not add claims the data does not support.
3. **Agree model, resolution, length and ratio, and confirm the cost** before
   the first call. Each model has its own endpoint, priced per second by
   resolution. Credits for 5 / 10 / 15 seconds:

   | Model (`<model>`)   | Resolution | 5 s | 10 s | 15 s | Notes                 |
   | ------------------- | ---------- | --- | ---- | ---- | --------------------- |
   | `minimax-h3`        | 768p       | 62  | 124  | 186  | image's ratio, 4–15 s |
   |                     | 2k         | 100 | 199  | 298  |                       |
   | `minimax-h3-max`    | 480p       | 41  | 82   | 123  | image's ratio, 5–15 s |
   |                     | 768p       | 62  | 124  | 186  |                       |
   |                     | 1080p      | 139 | 278  | 416  |                       |
   | `seedance-2-0-fast` | 480p       | 44  | 87   | 130  | with sound, 4–15 s    |
   |                     | 720p       | 93  | 186  | 279  |                       |
   | `seedance-2-0`      | 480p       | 72  | 143  | 215  | with sound, 4–15 s    |
   |                     | 720p       | 154 | 308  | 462  |                       |
   |                     | 1080p      | 384 | 768  | 1152 |                       |
   | `happywan`          | 480p       | 47  | 93   | 140  | 2–45 s                |
   |                     | 720p       | 93  | 186  | 279  |                       |
   |                     | 1080p      | 186 | 372  | 558  |                       |

   `aspect_ratio`: `9:16`, `1:1` or `16:9` for the Seedance models, plus
   `adaptive` (follow the image) for `happywan`. Default to
   `minimax-h3-max` 480p, 5 s for a first draft.

4. **Start the job** with `tools_video_generate_<model>` (dashes become
   underscores, e.g. `tools_video_generate_seedance_2_0`), or
   `ecomdata api call tools.video.generate.<model> --json '<json>'` as the
   fallback. Always send an `idempotency_key` such as `<asin>-<model>-v1`, so a
   retry after a timeout returns the same job and is not charged again. The
   older `tools_video_generate` with `tier` (`fast`, `standard`, `pro`) still
   works.
5. **Poll** with `tools_video_job` (free) using the returned `job_id`. Wait
   `retry_after_seconds` between calls; a job usually takes 1 to 5 minutes.
   Stop after about 15 minutes and give the user the `job_id` to check later.
6. **Deliver** `video_url` and tell the user it is deleted at
   `video_expires_at` (30 days), so they should download it.

## Failures

- `status: failed` with `refunded: true`: the credits were returned. On
  `CONTENT_REJECTED`, change the image or the prompt before trying again; on
  `GENERATION_FAILED`, one retry with a new `idempotency_key` is fine.
- `429 TOO_MANY_VIDEO_JOBS`: 3 jobs are already running. Wait for one to finish
  instead of retrying.
- `403 REGION_NOT_SUPPORTED`: video generation is not offered where the request
  came from. Do not retry.

Make several videos (for example one per shortlisted product) one at a time or
at most 3 at once, and confirm the total cost first.
