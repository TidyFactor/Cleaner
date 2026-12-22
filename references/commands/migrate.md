# Command: migrate

Runtime entry point for offloading heavy AI, IDE, or desktop application directories to a secondary NTFS drive using Directory Junctions (`mklink /J`).

## Dispatch steps

1. Load `../workflows/migrate-junction.md` — ordered pre-flight, verified copy, and junction verification sequence.
2. Load `../memory/storage-matrix.md` — standard paths and inviolable data boundaries.
3. Confirm target drive is NTFS, check destination collisions, and obtain user confirmation before closing running apps or moving data.

## Omissions

Never delete source directories unless `robocopy` exits with code `< 8`.
