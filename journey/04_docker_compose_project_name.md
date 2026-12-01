# 4. The Empty Database After a Folder Move

**Context:** reorganising the repository, which moved the Keycloak lab's Docker Compose files to a new folder.

**What happened:** starting the lab from the new folder brought up Keycloak with an empty database, as if all users, roles
and settings were gone.

**Root cause:** Docker Compose names its volumes after the folder it runs from. A new folder name meant new, empty volumes;
the real data was still in the old ones.

**Fix:** I pinned the Compose project name (`care-access-navigator-iam-lab`) so the lab always uses the same volumes,
wherever the files live, and bound Keycloak to localhost only.

**Lesson:** pin names that tools derive from folder paths before moving anything.
