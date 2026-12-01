# Changelog

All notable changes to this library are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the library
follows [Semantic Versioning](https://semver.org/).

## Unreleased

## 1.5.0 (2026-11-30)

- `select` takes `single`, which treats everything selected as one object:
  the faint line the model can leave where two objects meet (a bottle in
  front of its gift box), and gaps narrower than about 12 pixels on a 2000
  pixel photo, are closed, and the inside is made opaque. It also takes the
  edge controls of `remove_background`: `smooth` (0 to 10), `shift` (-10 to
  10 pixels) and `hardness` (0 to 100). Each is sent only when set. A
  `select` job takes them in `params`. Needs the API of 30 November 2026; an
  older one answers `400` (`BadRequestError`, "unknown parameter").

## 1.4.0 (2026-11-23)

- `remove_background` takes six options for the cutout's edge: `feather` (0
  to 10 pixels: how soft the edge is, 0 for the model's hard edge; left out,
  it grows with the photo), `smooth` (0 to 10: irons out ripples in the
  outline), `shift` (-10 to 10 pixels: moves the edge, inward when negative,
  which trims the light rim a dark subject shows on a dark background),
  `hardness` (0 to 100: narrows the edge after the feather), `decontaminate`
  (`False` keeps the photo's own colours in the soft edge; the API's default
  is `True`) and `solidify` (makes semi-transparent areas inside the subject
  opaque). Each is sent only when given, and `feather=0` and
  `decontaminate=False` are sent. The API checks the ranges and answers a
  value outside one with `400` (`BadRequestError`). A `remove-background` job
  takes them in `params`. Needs engine 0.1.16 (`feather` alone, 0.1.13).

## 1.3.0 (2026-11-20)

- `remove_background` takes `model`, the model that finds the subject:
  `"atlas"` (the API's default) for everyday product photos, `"lumen"` for
  pale packaging on a light backdrop and close-ups where the product fills the
  photo, `"muse"` for people. Each costs the same. It takes those names or
  any other string, so a model the API adds later works without a new
  release; it is sent only when given, and works with `studio`. A
  `remove-background` job takes it in `params`. Needs engine 0.1.14.

## 1.2.0 (2026-11-16)

- `ImageResult` has `barcodes`, `text` and `text_truncated`: what a `run`
  recipe's reading steps, `[barcodes]` (optionally `all_formats = true`) and
  `[text]`, read, from the `X-Barcodes`, `X-Text` and `X-Text-Truncated`
  headers. `barcodes` is a list of `Barcode` (now exported) and `text` the
  lines top to bottom; each is `None` when its step was not in the recipe
  (and when the header is not JSON of the expected shape), `[]` when it ran
  and found nothing. Job items keep them. Reading steps need the engine
  release with Vallic/photos#7; an older engine answers `422`.
- `preset(name)`: a built-in preset's recipe as TOML text
  (`GET /v1/presets/{name}`); an unknown name raises `NotFoundError`.

## 1.1.0 (2026-11-16)

- `remove_background` takes `studio`, for studio shots (a product on a plain,
  light backdrop): it also keeps what clearly stands out from the backdrop and
  touches the product, such as the gift box, case or lid shown with a bottle.
  It is sent only when given.
- The docs of `subject_found` and `JobItemResult.remove_background()`: since
  engine 0.1.9 the API returns the photo as it was, with
  `X-Subject-Found: false`, whenever no subject is found (under 3% of the
  photo), not only for an empty canvas.

## 1.0.0 (2026-11-13)

First version.

- `identify` matches against the organisation's own catalogues (uploaded in
  the console; turned on per organisation). Without it the API answers
  `404 not_found` (`NotFoundError`). A catalogue is one of seven kinds of
  product, and the evidence and the label's values follow it: `sku`, `brand`,
  `quantity`, `pack`, `spf`, `strength`, `count`, `spec`, `model` beside the
  wine and spirits ones.
- `Photos` (sync) and `AsyncPhotos` (asyncio) clients for every endpoint of
  the Photos.sh API: remove background, resize, upscale, erase, remove text,
  run (presets and recipes), fix, check, read barcodes, read text, read
  label, identify, account, presets, marketplaces, health, webhook secret.
- The API's newer tools: `enhance`, `crop`, `watermark` (text or an image),
  `expand`, `vectorize`, `blur_faces`, `id_photo`, `denoise`, `colorize`,
  `select` and `restore_faces`; `palette`, `find_faces` and `caption`, which
  return JSON; and `id_photos`, the documents `id_photo` knows.
- `remove_background` can stage the cutout: `width`, `height`, `fill`,
  `align`, `shadow`, `reflection`, `blur` and `background_image` (sent as
  the `background` part). `resize` takes `trim`, `trim_tolerance` and `dpi`.
- Batch jobs: `jobs.create`, `get`, `list`, `delete`, `item` and `wait`.
  In a job's `params`, an option that repeats (`point` and `exclude` of
  `select`) is a list.
- `JobItemResult.remove_text()` and `.fix()` give the typed results of
  `remove-text` and `fix` jobs (`removed`/`kept`, `passed`/`findings`), and
  raise `PhotosError` when the server did not keep those headers on the item.
  `.crop()`, `.vectorize()`, `.blur_faces()`, `.restore_faces()`,
  `.id_photo()` and `.select()` do the same for those jobs.
  `.remove_background()` gives `subject_found` and does not raise, because
  the API sends that header only for an empty canvas.
- Typed results: `ImageResult` and its subclasses for images
  (`RemoveBackgroundResult` and `CropResult` with `subject_found`,
  `RemoveTextResult`, `FixResult`, `VectorizeResult` with `paths`,
  `BlurFacesResult` with `faces`, `RestoreFacesResult` with `faces` and
  `faces_skipped`, `IdPhotoResult` with `passed`, `findings` and `head_mm`,
  `SelectResult` with `score`), `TypedDict`s for JSON.
- Typed errors by API error code; retries for `503` and connection failures.
- `photos_sh.webhooks.verify` for webhook deliveries.
