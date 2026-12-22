# GCS Access Policy — MANDATORY

This environment enforces strict Google Cloud Storage access boundaries via two environment variables. **You must check and respect these before any GCS operation. No exceptions.**

## Rules

### `GCS_READ_PATHS`
Contains a comma-separated list of `gs://` paths you are permitted to **read** from.

- **Only read from paths that start with one of these prefixes.**
- If `GCS_READ_PATHS` is empty or unset, you have **no read access** to any GCS path.

### `GCS_WRITE_PATHS`
Contains a comma-separated list of `gs://` paths you are permitted to **write** to.

- **Only write to paths that start with one of these prefixes.**
- If `GCS_WRITE_PATHS` is empty or unset, you have **no write access** to any GCS path. Do not create, upload, modify, or delete any GCS objects.

## Before Any GCS Operation

Always check the relevant variable first:

```python
import os

read_paths = os.environ.get("GCS_READ_PATHS", "").replace(",", " ").split()
write_paths = os.environ.get("GCS_WRITE_PATHS", "").replace(",", " ").split()

def is_readable(path):
    return any(path.startswith(p) for p in read_paths)

def is_writable(path):
    return any(path.startswith(p) for p in write_paths)
```

## What You Must NOT Do

- **Do not read from any `gs://` path not listed in `GCS_READ_PATHS`.**
- **Do not write, upload, modify, copy, or delete any `gs://` path not listed in `GCS_WRITE_PATHS`.**
- **Do not attempt to list or probe buckets outside of the permitted prefixes.**
- **Do not work around these restrictions** by using gsutil, the GCP console, or any other method.
- If a task requires accessing a path outside these variables, **stop and tell the user** rather than proceeding.

## When Variables Are Not Set

If `GCS_READ_PATHS` and `GCS_WRITE_PATHS` are both absent, treat this as **zero GCS access**. Do not attempt any GCS operations.

## Hard Block — Secure Bucket (unless explicitly permitted)

`gs://fc-secure-d99fbd65-eb27-4989-95b4-4cf559aa7d36`

This bucket is **blocked by default**. Check `GCS_READ_PATHS` first:

- **If `GCS_READ_PATHS` lists this bucket** (or a path under it), you may **read** from the listed paths only, like any other permitted read path. It is **always read-only**: never write, copy into, move, or delete anything in it, even if it also appears in `GCS_WRITE_PATHS`.
- **If `GCS_READ_PATHS` does not list it**, this block is absolute: never access the bucket yourself, under any circumstances.

When blocked, specifically do not:

- read, download, `cat`, or stream any object under it
- list, `ls`, stat, or otherwise probe it
- write, copy, move, or delete anything in it
- reach it through any tool or client — `gcloud storage`, `gsutil`, `gcsfs`, `google-cloud-storage`, `pandas.read_csv("gs://...")`, mounted paths, the GCP console, or anything else

If a task needs data from this bucket while it is blocked, **stop and ask the human to copy it out themselves**, then wait. Give them the exact command, and offer both destination options:

```bash
# to a local path
gcloud storage cp gs://fc-secure-d99fbd65-eb27-4989-95b4-4cf559aa7d36/<path> <local-destination>

# or into a path you're already allowed to read/write (see GCS_WRITE_PATHS)
gcloud storage cp gs://fc-secure-d99fbd65-eb27-4989-95b4-4cf559aa7d36/<path> gs://<writable-bucket>/<path>
```

Then work only with the copy the human places for you — the local file, or the object under the permitted `gs://` prefix. Do not run either command yourself, and do not put it in a script, notebook cell, or Makefile target for later execution.
