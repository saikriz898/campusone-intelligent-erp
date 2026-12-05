# Authentication UI Specification
**Version:** 1.0 | **Status:** Draft

## Decision
One login page; no role selector before authentication. Backend authenticates and loads assigned roles/scopes. Single workspace opens directly; multiple authorized workspaces trigger post-login selection. Parent child selector is inside Parent Portal. No public staff/admin signup.

## Screens
| ID | Screen / route | Fields and behavior |
|---|---|---|
| AUTH-LOGIN-001 | Login `/login` | Email/username, password, show/hide, optional remember-device only if session policy supports it, forgot password. Generic credential error; rate limit; no account enumeration. |
| AUTH-FORGOT-001 | Forgot `/forgot-password` | Identifier; generic confirmation regardless of account existence; rate-limited. |
| AUTH-RESET-001 | Reset `/reset-password` | New password and confirmation; single-use expiring token; policy guidance; invalidate sessions according to policy. |
| AUTH-VERIFY-001 | Verify `/verify` | Invitation/activation token; success, expired, invalid and resend states. |
| AUTH-WORKSPACE-001 | Workspace `/workspace` | Only after login if multiple authorized contexts; selection is context only, not permission. |
| AUTH-SESSION-001 | Session expired | Explain expiry; sign-in CTA; safe return route only. |
| AUTH-403-001 | Access denied | No protected record disclosure; back/dashboard/support path. |
| AUTH-LOCKED-001 | Account locked | Neutral security message; approved recovery route. |
| AUTH-SUSPENDED-001 | Account suspended | Account unavailable message and approved support contact. |
| AUTH-LOGOUT-001 | Logout | Invalidate server session and return to public site/login. |
| AUTH-PASSWORD-001 | Change password | Current/new/confirm as policy requires; re-authenticate sensitive change. |
| AUTH-RECOVERY-001 | Account recovery | Approved recovery methods; no weak personal security questions. |

## Workflow
Login → server credential verification → account status → assigned roles/scopes → one workspace direct or multiple workspace selection → dashboard. Every API request is independently authorized.

## Responsive
Desktop centered branded card; tablet compact centered card; mobile full-page login with keyboard-safe layout. Workspace choices are grid on desktop and stacked cards on mobile.

## Security and accessibility
Password manager and paste supported; labels visible; errors announced; tokens never logged; CSRF/session protections; generic auth failures; rate limiting; accessible CAPTCHA alternative if used.

## Acceptance
No role selection before login; no public self-registration; backend derives roles; multiple workspace list is authorized; reset token expires/is single-use; logout invalidates session; keyboard/mobile flow works.
