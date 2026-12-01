# 5. No VirtualBox on Apple Silicon

**Context:** Incident Response 1 expected a Parrot OS virtual machine on VirtualBox with a Wazuh dashboard.

**What happened:** VirtualBox needs administrator rights that were not available on my Apple silicon Mac.

**Fix:** I built the lab on Debian 12 under QEMU with a real Wazuh 4.9.2 manager and agent, mapped every step of the
original instructions to its equivalent, and recorded the difference as exception EX-06 for instructor review.

**Lesson:** when a required tool is not available, find an honest equivalent and document the deviation openly.
