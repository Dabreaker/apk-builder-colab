# 📦 apk-builder-colab

**One notebook. Any APK. Forever.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Dabreaker/apk-builder-colab/blob/main/apk_builder_colab.ipynb)

Or paste this in your browser: `https://colab.research.google.com/github/Dabreaker/apk-builder-colab/blob/main/apk_builder_colab.ipynb`

This repo contains exactly one notebook — **`apk_builder_colab.ipynb`** — a universal
**APK builder** for Android projects hosted on GitHub. It is designed to be written once
and **never edited again**: everything project-specific flows in from the target repo.

## What it does (run-time flow)

```
  you paste          notebook                   your project repo
  ──────────  →  1. clone it  ─────────────→   (any Android Gradle project)
  REPO_URL        2. read apk-build.json  ←──   apk-build.json (build manifest)
                  3. install JDK + Android SDK (+ NDK/CMake for native C++)
                  4. ./gradlew → APK
                  5. upload APK → cloud storage of your choice
```

## The frozen-notebook contract

- ❌ No per-project data inside the notebook — not repo URLs, not SDK versions, not paths.
- ✅ Target repo provides **`apk-build.json`** at its root:

| Field | Meaning | Default |
|---|---|---|
| `name` | App display name | repo name |
| `projectDir` | folder containing `gradlew` | `.` |
| `gradleTask` | e.g. `:app:assembleDebug` | `:app:assembleDebug` |
| `apkGlob` | where the APK lands, relative to `projectDir` | `app/build/outputs/apk/debug/*.apk` |
| `apkName` | output filename; placeholders `{shortsha} {date} {time}` | `<repo>-{shortsha}.apk` |
| `blobPath` | destination path for Vercel Blob / S3 | `apk/<repo>/<repo>-{shortsha}.apk` |
| `sdk.platform` | SDK platform to install | `android-36` |
| `sdk.buildTools` | build-tools version | `36.0.0` |
| `sdk.ndk` | NDK version (`null` to skip) | `29.0.14206865` |
| `sdk.cmake` | CMake version (`null` to skip) | `3.31.6` |

Every field is optional — a plain Android app builds with zero config.

## Setup (once)

**Colab secrets** (left sidebar → 🔑):

| Secret | Purpose |
|---|---|
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob backend |
| `GITHUB_TOKEN` | clone a private repo (scope: contents:read) |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (+ optional `AWS_DEFAULT_REGION`) | S3-compatible backend |

## Usage

1. Open the notebook via the badge above (or upload it once to Drive — that's the one and only upload ever).
2. Set `REPO_URL` (and optionally `BRANCH`, storage backend, blob access).
3. **Runtime → Run all.**
4. Read the final cell for the download URL / path.

## Storage backends

| Backend | Result |
|---|---|
| `vercel_blob` | APK → Vercel Blob store; public or private per `BLOB_ACCESS`; prints the public URL |
| `google_drive` | APK copied into `My Drive/<DRIVE_DIR>/` |
| `s3` | `boto3.upload_file` to AWS S3 **or any S3-compatible** store (R2, Backblaze B2, MinIO) via `S3_ENDPOINT` |
| `download` | browser download from Colab |

Need a brand-new backend later? That's a deliberate one-time notebook edit — everything else still flows from the repo.

## Why this design

Compile hardware shouldn't be your laptop. Colab gives you a fresh Ubuntu VM with

~12+ GB RAM and full network, GitHub hosts the source of truth, and this notebook is the stable glue — so making the next APK is just **push → Run all**.

## First project using it

[`dabreakr-craft`](https://github.com/Dabreaker/dabreakr-craft) — a C++ / OpenGL ES voxel survival game for Android 13+.
