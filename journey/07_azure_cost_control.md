# 7. Keeping the Cloud Bill at Zero

**Context:** Cloud Security 1 ran on a pay-as-you-go Microsoft Azure subscription with no free credit.

**What happened:** the first invoice (October 2026) came to $30.66, mostly from the Bastion host used for secure VM access.

**Fix:** after the evidence was captured, I deleted every billable resource, kept only free governance items, and added a
budget guard that alerts at $1. Spend stayed at $0 from October 14. After the program, the remaining resources were deleted
and the subscription was cancelled (December 1, 2026); the PDFs and screenshots in [`cloud_security_1/`](../cloud_security_1/)
are the record of the build.

**Lesson:** cost is a real constraint on security and compliance; plan for it and govern gaps openly.
