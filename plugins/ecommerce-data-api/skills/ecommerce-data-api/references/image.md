# Product & Marketing Images: from a chosen product to listing visuals

Use this after product research, when the user wants product photography,
lifestyle scenes, A+ graphics, posters, or transparent cutouts for a product
they picked.

## Recipe

1. **Reuse product reference images when editing a real product.** Take the
   main image URL from data already fetched (for example the image field of an
   Amazon product detail) and pass it in `image_urls` (public HTTPS URLs only;
   never invent a URL and never pass base64). Omit `image_urls` for pure
   text-to-image generation.
2. **Write the prompt** from facts already in hand: subject, scene, lighting,
   composition, and any short on-image headline. Do not add claims the data
   does not support.
3. **Agree model, resolution and aspect ratio, and confirm the cost** before
   the first call. Each model has its own endpoint, priced per image by
   resolution (1 image per job):

   | Model (`<model>`) | Resolutions & Credits                     | Default | Max refs | Notes                                                                                              |
   | ----------------- | ----------------------------------------- | ------- | -------- | -------------------------------------------------------------------------------------------------- |
   | `nano-banana-2`   | `1k`: 3, `2k`: 4, `4k`: 4                 | `1k`    | 14       | Fast all-rounder, strong English text                                                              |
   | `nano-banana-pro` | `1k`: 5, `2k`: 5, `4k`: 7                 | `1k`    | 14       | High-fidelity detail and lighting                                                                  |
   | `nano-banana-3`   | `1k`: 3, `2k`: 4, `4k`: 4, `8k`: 5        | `1k`    | 14       | Crisp small text & detail up to `8k`, supports `background: "transparent"` PNG & ultra-wide ratios |
   | `gpt-image-2`     | `1k`: 2, `2k`: 4, `4k`: 5                 | `1k`    | 15       | Lowest cost at 1K, strong instruction following                                                    |
   | `seedream-5-5`    | `1k`: 5, `1.5k`: 7, `2k`: 7, `4k`: 14     | `2k`    | 10       | Strong bilingual typography, supports `background: "transparent"` PNG & `4k`                       |
   | `flux-3-image`    | `1k`: 11, `1.5k`: 16, `2k`: 22, `4k`: 132 | `1k`    | 10       | Photorealistic studio rendering                                                                    |

   Default to `nano-banana-3` (`1k`, 3 credits; up to `8k`, 5 credits) or
   `gpt-image-2` (`1k`, 2 credits) for drafts and sharp text/detail, and
   `seedream-5-5` (`2k`, 7 credits; `4k`, 14 credits) or `nano-banana-3` for
   bilingual posters or transparent PNG cutouts (`background: "transparent"`,
   `output_format: "png"`).

4. **Start the job** with `tools_image_generate_<model>` (dashes become
   underscores, e.g. `tools_image_generate_nano_banana_2` or
   `tools_image_generate_seedream_5_5`), or
   `ecomdata api call tools.image.generate.<model> --json '<json>'` as the
   fallback. Always send an `idempotency_key` such as `<asin>-<model>-v1`, so a
   retry after a timeout returns the same job and is not charged again.
5. **Poll** with `tools_image_job` (free) using the returned `job_id`. Wait
   `retry_after_seconds` (3 s) between calls; most images finish in 15 to 60
   seconds (`flux-3-image` at `4k` can take several minutes). Stop after about
   5 minutes and give the user the `job_id` to check later.
6. **Deliver** `image_url` and tell the user it is deleted at
   `image_expires_at` (30 days), so they should download it.

## Failures

- `status: failed` with `refunded: true`: the credits were returned. On
  `CONTENT_REJECTED`, revise the prompt or reference images before trying again;
  on `GENERATION_FAILED`, one retry with a new `idempotency_key` is fine.
- `429 TOO_MANY_IMAGE_JOBS`: 5 jobs are already running. Wait for one to finish
  instead of retrying.
- `403 REGION_NOT_SUPPORTED`: image generation is not offered where the request
  came from. Do not retry.
- Remind users they must hold rights to submitted reference images and prompts;
  outputs carry no trademark or copyright clearance guarantee.
