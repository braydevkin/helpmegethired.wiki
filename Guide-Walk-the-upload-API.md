# Guide: Walk the upload API

Take a Resume PDF from an upload to a confirmed Profile by hand, in Swagger UI, one route at a time.

The API describes itself: an OpenAPI 3.1 document generated from the shared schemas (ADR-0022) and served by Swagger UI at `/docs` while the stack runs in development. This guide walks the resume and Profile routes with it. The Playwright scenario `e2e/tests/resume-upload.api.spec.ts` is the automated twin of these steps and runs on every pull request; when the two disagree, the scenario is right and this page is fixed.

Every screenshot below was taken on the Docker Compose stack in Chromium at 1440 x 900, with `API_PORT` set to 3201 because another project held 3001 on that machine; with the committed `.env.example` the same page sits on 3001.

## Before you start

1. Start the stack: `docker compose --env-file .env.example up --build --detach --wait`. The web app answers on `WEB_PORT` (3000) and the API on `API_PORT` (3001).
2. Open `http://localhost:3001/docs`. The page lists every route with its request and answer schemas. It answers `404` in production; nothing here is deployed.
3. You need a Session. The API accepts only the bearer token Auth.js issues inside the web app, and no route exchanges a code for a token:
   - Sign up or sign in at `http://localhost:3000/sign-up`. In development the code arrives in the API logs and at `http://localhost:3000/development/verification-code?email=<your address>`.
   - In the browser's developer tools, copy the value of the `session` cookie of `localhost:3000`.
   - In Swagger UI, press **Authorize**, paste the value, and press **Authorize** again. The lock icons close: every following call carries `Authorization: Bearer <value>`.

![Authorize with the Session token](guides/upload-api/01-authorize.png)

## The walk

Use `apps/api/test/fixtures/resumes/corpus/ada-single-column-en.pdf` from the repository: a synthetic resume whose expected Profile is committed beside it, so you know what to look for. For each request, press **Try it out**, fill the fields, and press **Execute**.

### 1. `GET /profile` before anything

An Account that has not uploaded anything has an empty Profile: no source, empty lists, no review flags. Keep this shape in mind; the last step turns it into a full one.

![The empty Profile](guides/upload-api/02-empty-profile.png)

### 2. `POST /resumes`: reserve the upload

Send the file name, its size in bytes, and its SHA-256 (`sha256sum` on Linux and macOS, `Get-FileHash` on Windows). The API answers `201` with the record, `pending`, and a presigned `PUT`: the URL, the method, and the headers to send with it, valid for five minutes. Copy the record `id` and the whole `upload` object.

![Reserve the upload](guides/upload-api/03-request-upload.png)

### 3. `PUT` the bytes to storage

This one goes to the object store, not to the API, so Swagger UI cannot send it. From a terminal, send the file to the presigned URL with the headers the receipt gave you, for example with curl:

```
curl --request PUT "<upload.url>" \
  --header "content-type: application/pdf" \
  --header "content-length: <sizeBytes>" \
  --header "x-amz-checksum-sha256: <the base64 of the SHA-256>" \
  --data-binary @apps/api/test/fixtures/resumes/corpus/ada-single-column-en.pdf
```

Send exactly the headers in `upload.headers`; the store refuses a different size, type, or checksum, and the URL expires. The store answers `200` with an empty body.

### 4. `POST /resumes/{id}/complete`: tell the API the bytes are there

The API heads the object, compares its size with the declared one, marks the record `uploaded`, and adds the extraction job. It answers `202`. A `409 upload_incomplete` means the object is not there yet or has another size; a `409 ingestion_active` means the Account already has an upload or an Ingestion in flight.

![Complete the upload](guides/upload-api/04-complete.png)

### 5. `GET /resumes/{id}`: watch the pipeline

Poll the record. It goes `uploaded`, then `processing` while the worker extracts the text and the Ingestion builds the Profile, with the Progress percentage rising as each Segment completes its Steps, then `done`. Send the `ETag` of the last answer as `If-None-Match` to get `304` while nothing changed, which is what the upload page does. A refused file ends `failed` with one error code (`not_pdf`, `too_large`, `too_many_pages`, `encrypted_pdf`, `corrupt_pdf`, `scanned_pdf`, `extraction_failed`, `profile_build_failed`).

![The record while processing](guides/upload-api/05-processing.png)

![The record once done](guides/upload-api/06-done.png)

### 6. `GET /profile`: the Profile the Ingestion built

The seven parts as the parser recognised them, the years of experience derived from the Experiences, the source Uploaded Resume, and the review flags: one per field recognised with low Confidence, plus a name or e-mail mismatch with the Account. Compare with `apps/api/test/fixtures/resumes/corpus/expected/ada-single-column-en.json`.

![The built Profile](guides/upload-api/07-profile.png)

### 7. `POST /profile/confirm`

Records the confirmation time and clears the review flags. Calling it again keeps the same time. A re-upload starts a new Ingestion whose completion replaces these rows and resets the confirmation.

![The confirmed Profile](guides/upload-api/08-confirm.png)

## Try a hostile file

Repeat steps 2 to 5 with `apps/api/test/fixtures/resumes/hostile/wrong-magic-bytes.pdf`, an HTML page saved with a `.pdf` name. Storage accepts the bytes, the worker refuses them, and the record ends `failed` with `not_pdf` while the Profile from the first resume stays as it was. The other hostile fixtures and their codes are listed in `apps/api/test/fixtures/resumes/hostile/README.md`.

![A hostile file refused](guides/upload-api/09-failed.png)

## Where the rest is

- The contract: `apps/api/openapi/openapi.json`, regenerated with `pnpm --filter @helpmegethired/api openapi` and checked in CI.
- The pipeline behind the routes: `docs/architecture.md`, "Resume upload and extraction".
- The automated twin: `e2e/tests/resume-upload.api.spec.ts`, run by the CI `e2e` job against the compose stack.
