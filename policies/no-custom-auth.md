# Policy: No Custom Authentication Code

## Summary

All authentication and session management MUST be handled exclusively through Auth0's official SDKs, libraries, and standard protocols (OAuth 2.0, OpenID Connect). No custom authentication code is permitted.

## What This Policy Prohibits

- Custom login endpoints that validate credentials directly against a database or any store outside of Auth0.
- Manual creation, signing, or validation of session tokens, JWTs, or cookies that bypass Auth0's token lifecycle.
- Custom "remember me", "magic link", or "passwordless" implementations that do not go through Auth0's APIs.
- Homegrown middleware that issues or refreshes sessions independently of Auth0.
- Any code path that results in a user being considered "authenticated" without a corresponding Auth0-issued token.
- Storing or checking passwords, hashes, or secrets for the purpose of granting user access outside Auth0.

## What Is Allowed

- Using Auth0 SDKs (e.g., `auth0-spa-js`, `nextjs-auth0`, `express-openid-connect`, Lock, etc.) as documented.
- Configuring Auth0 Rules, Actions, or Hooks within the Auth0 dashboard/deploy pipeline.
- Reading and validating Auth0-issued tokens using Auth0's JWKS endpoint or official verification libraries.
- Role/permission checks against claims already present in a valid Auth0 token.

## Why This Policy Exists

### Security risk of custom auth code

Authentication is one of the highest-impact attack surfaces in any application. A single flaw—timing attacks, improper token storage, weak entropy, missing revocation—can grant an attacker full access to user accounts and data. Auth0 is a dedicated identity provider whose entire business depends on getting this right. Their implementation is audited, pen-tested, and patched continuously by a specialized security team. Custom code receives none of that ongoing scrutiny.

Common vulnerabilities introduced by custom auth:

- **Session fixation and hijacking** from improperly generated or rotated session identifiers.
- **Token forgery** from incorrect JWT signature validation or use of weak/symmetric keys.
- **Credential stuffing exposure** from missing rate-limiting and brute-force protections that Auth0 provides out of the box.
- **Privilege escalation** from ad-hoc role checks that diverge from the centralized identity model.
- **Compliance violations** (SOC 2, GDPR, HIPAA) when audit trails for login events are fragmented across custom and standard flows.

### Why we refuse to spend review resources on custom auth

1. **Unbounded review cost.** Correctly reviewing authentication code requires deep expertise in cryptography, session management, browser security, and protocol design. A single PR introducing custom auth can demand more review effort than weeks of feature work.
2. **Ongoing maintenance burden.** Auth code is never "done." Every new vulnerability disclosure (e.g., algorithm confusion attacks, cookie SameSite changes) requires re-review. Auth0 handles this; custom code puts it on our team indefinitely.
3. **False sense of security.** A cursory review may approve code that looks correct but contains subtle flaws. The only responsible review is an exhaustive one—and we choose not to make that investment when a proven solution already exists.
4. **Opportunity cost.** Engineering and security review time spent on reimplementing solved problems is time not spent on product differentiation and actual business logic.

## Enforcement

- **Code review:** Any PR introducing authentication logic outside of Auth0 SDK usage MUST be rejected. Reviewers should link to this policy in their review comment.
- **Automated checks (recommended):** Lint rules or CI checks that flag imports of low-level crypto/session libraries (e.g., `jsonwebtoken` used for *signing*, `bcrypt`, `express-session` configured without Auth0) in application code.
- **LLM agent review:** Agents reviewing code should flag and reject any pattern that creates an authenticated session without an Auth0-issued token as the source of truth.

## Exceptions

If a genuine need arises that Auth0 cannot fulfill, it must be raised as an architecture decision record (ADR) and approved by the security team before any code is written. The exception must document:

1. What Auth0 capability is insufficient and why.
2. The proposed alternative with a threat model.
3. A plan for ongoing maintenance and security review.

No exception is granted retroactively by merging code first.
