# 2. Recovering a Corrupted GRC Database

**Context:** moving CISO Assistant, my GRC system of record, from a Windows laptop to my Mac (November 2026).

**What happened:** the database was copied into an archive while the application was still running. On the Mac the SQLite
database was corrupted and the application would not start cleanly.

**Fix:** I recovered the data with SQLite's `.recover` command, rebuilt the one user record that was lost, verified the
risks, controls and evidence were intact, and kept backups outside the repository. The project registers were then
reloaded through scripted, repeatable loaders (`Care_Access_Navigator/10_Scripts/04_CISO_Assistant/`).

**Lesson:** stop a service before copying its data, and keep a tested way to rebuild it from source.
