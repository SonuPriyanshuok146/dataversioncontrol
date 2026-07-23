# Data Version Control (DVC)

## Introduction

Data Version Control (DVC) is an open-source tool designed to bring the power 
of version control to machine learning and data science projects. While Git 
is excellent for tracking source code, it was never built to handle large 
datasets, machine learning models, or binary files efficiently. DVC solves 
this problem by working alongside Git to version large files without 
bloating the Git repository.

---

## Why DVC Was Needed

In traditional software development, Git handles version control very well 
because source code files are small and text-based. However, in data 
science and machine learning projects, we deal with:

- Large datasets (CSV, images, videos, audio files)
- Trained ML models (which can be several GBs in size)
- Frequent changes to data and experiments
- Need for reproducibility across different versions of data/models

If we try to store these large files directly in Git:

- The repository size grows massively
- Cloning/pulling the repo becomes very slow
- GitHub/GitLab impose file size limits (e.g., 100MB per file on GitHub)
- Collaboration becomes painful since everyone downloads huge files 
  even if they don't need them

This is exactly why DVC was created — to track large files and datasets 
**outside** of Git, while still letting Git manage lightweight metadata 
that points to those files.

---

## How DVC Works with Large Files

DVC does not store your actual large files inside the Git repository. 
Instead, it works like this:

1. **Tracking a file**
   When you run:

DVC moves/copies the actual file into its internal cache and creates a 
   small `.dvc` file (a text pointer file) like `dataset.csv.dvc`.

2. **Git tracks the pointer, not the data**
   The `.dvc` file contains metadata such as:
   - File hash (MD5 checksum)
   - File size
   - Path information

   This small `.dvc` file is what gets committed to Git — not the actual 
   large dataset.

3. **Actual data storage**
   The real data is stored in:
   - DVC's local cache (`.dvc/cache`)
   - Or a remote storage (Google Drive, AWS S3, Azure Blob, SSH server, 
     local network drive, etc.)

4. **Syncing data**
   - `dvc push` → uploads the actual data to remote storage
   - `dvc pull` → downloads the actual data from remote storage based on 
     the `.dvc` pointer file

5. **Version switching**
   Since Git tracks the `.dvc` file's history, switching to an older Git 
   commit will also let DVC restore the exact matching version of the 
   large file:

---

## Conclusion

DVC bridges the gap between traditional version control (Git) and the 
unique requirements of data science workflows. By separating code 
versioning from data versioning, it allows teams to manage large 
datasets and models efficiently, ensure reproducibility, and 
collaborate smoothly without overwhelming Git repositories.