# 1. The Leaver Who Could Still Sign In

**Context:** testing the joiner-mover-leaver process for the fictional employee Jeevan Smith (Billing).

**What happened:** at 18:13 Jeevan's account was disabled in Microsoft Entra ID and Microsoft refused his sign-in. When I
checked again at 18:25, his federated copy in Keycloak was still enabled with the billing role.

**Root cause:** federation copies an identity into Keycloak. Disabling the source account does not disable the copy.

**Fix:** the Keycloak account was disabled and the role removed; the leaver step in `can_iam.py` now disables the Keycloak
copy too. Automatic deprovisioning triggered by Entra ID is not built yet, so it is tracked openly as finding CAN-FIND-001
and High risk R02 in CISO Assistant, with an owner and a due date.

**Lesson:** configured is not the same as working. Always test the person who should be stopped, not just the one who
should get in. Each copy of an identity needs its own control.

Evidence: [`JML lifecycle evidence`](../Care_Access_Navigator/06_Evidence/07_JML_Lifecycle/Care_Access_Navigator_JML_Lifecycle_Evidence.pdf)
