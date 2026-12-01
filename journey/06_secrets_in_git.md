# 6. Passwords in a Public Repository

**Context:** this repository is public. Early in the project, lab-only passwords for the local Keycloak lab were committed.

**What happened:** I found the passwords in the repository history during a review.

**Fix:** the `.env` file is now untracked and git-ignored, an `.env.example` holds placeholders, and the lab only listens on
localhost. The issue is recorded as exception EX-07 with a corrective action to rotate the lab passwords.

**Lesson:** treat a mistake as a governed exception with an owner and a fix, not something to hide.
