# Sahien — portable public backups

*November 29, 2026. Preservation procedure; not a claim that an off-platform copy already exists.*

## Download

- [Latest public snapshot (ZIP)](https://github.com/daneleemorton-beep/Sahien/archive/refs/heads/main.zip): generated from the current main branch on request. Includes tracked public files; not private submissions or third-party hosted content.
- For a stable revision, use https://github.com/daneleemorton-beep/Sahien/archive/COMMIT_SHA.zip with a full verified commit SHA replacing COMMIT_SHA. Record that SHA alongside the downloaded copy.
- Unzip offline and open START_HERE.md, SAHIEN_CONTINUITY.md and SAHIEN_INDEX.json. The website source is in docs/. Some remote images and links require network access.

## Keep independent copies

A link to GitHub or a second copy within GitHub is not an independent backup. Once a week and after major changes, download a new snapshot and save it on a local device and a separate, access-controlled storage service or external drive. Retain the latest validated version. Avoid public mirrors of personal testimony or media without applicable permission. Review correction and withdrawal notices before redistributing or restoring older copies. Delete obsolete private copies when appropriate; public history may persist elsewhere.

## Repeatable local procedure (Git and Python 3.10+)

Clone once: `git clone https://github.com/daneleemorton-beep/Sahien.git`. Run the following from the clone:

```sh
git pull --ff-only
python backup_public.py /path/to/independent/backup/folder
```

The script exports the current committed tree (not untracked working files or full Git history), names it with the UTC timestamp and commit, tests archive integrity, and writes a SHA-256 checksum and metadata file. A checksum detects accidental corruption relative to an independently held reference; it does not prove truth, consent, authorship or authenticity. Run on a weekly schedule using your own trusted operating-system scheduler if desired. No external upload or background connection is performed by the script.

## Restore

Verify the checksum, unzip into a new folder, and review permission and withdrawal records before reuse. Read governance first. To host elsewhere, publish only the authorized subset; review external assets, form endpoint, domain and links. The domain registration, GitHub issues, external submissions, accounts, service configuration, and model memory are not included. Retain independent records of those resources separately if appropriate; never put credentials or private submissions into the public archive.

The GitHub ZIP updates with repository changes; an off-platform backup becomes independent only once a separate copy has actually been retained. No automatic successor or autonomous replication is authorized.
