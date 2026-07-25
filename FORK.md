# Fork notes

This is LockedIn AI's fork of [QuackbackIO/quackback](https://github.com/QuackbackIO/quackback),
running our feedback portal at <https://feedback.lockedinai.com>.

The fork is public. GitHub does not allow a fork of a public repo to be made
private, and AGPL-3.0's network clause expects the modified source we run as a
service to be available to its users anyway.

## Deployment

Railway builds this repo's `main` branch using `apps/web/Dockerfile`
(`RAILWAY_DOCKERFILE_PATH`), alongside Postgres (`pgvector/pgvector:pg18`),
Dragonfly for the BullMQ queue, and a Railway bucket for uploads. Merging to
`main` deploys.

All secrets live in Railway environment variables — never in this repo. Note
that self-hosted Quackback reads OAuth provider credentials (Google, Clerk,
etc.) from the database via the admin UI, **not** from environment variables;
the `GOOGLE_CLIENT_ID`-style vars in the upstream self-hosting docs are not read
by the app.

## Staying in sync with upstream

```bash
git fetch upstream
git merge upstream/main
```

Or use GitHub's **Sync fork** button. `main` is protected (PR + 1 approval), so
a sync that cannot fast-forward should go through a branch and a PR.

Keep our diffs small and localized. Every deviation below is a merge conflict
waiting to happen, so prefer configuration over patches, and upstream the fix
when it is a general bug rather than a local preference.

## Deviations from upstream

### Omit the OIDC `prompt` parameter

- Files: `apps/web/src/lib/server/auth/build-oauth-configs.ts`,
  `apps/web/src/lib/server/functions/sso-test.ts`
- PR: [#1](https://github.com/lockedinai/quackback/pull/1)

Upstream hardcodes `prompt: 'select_account'` on every OIDC provider to force
the IdP account picker. Clerk does not support that value and rejects the
authorize request outright:

```
invalid_request — Used unknown value '[select_account]' for prompt parameter
```

We omit `prompt` and take the IdP's default, which also matches what a feedback
portal wants: someone already signed in to the product should not have to
re-authenticate to leave feedback.

The same commit drops `prompt: 'login'` from the SSO test handshake. Production
sent `select_account` while the test sent `login`, so the admin UI could report
a connection as **Verified** while real sign-in was broken. The test flow is
documented to mirror production precisely to prevent that.

This is a general bug, not a local preference — it should go upstream so we can
drop the patch.

## Debugging notes

Things that cost us hours and are not obvious from the code:

- **A new identity provider is created disabled.** The enable toggle lives on
  the provider list row, not in the editor dialog. Until it is on,
  `buildGenericOAuthConfigs` skips registration and
  `/api/auth/oauth2/callback/<registrationId>` returns 404.
- **Clerk's OAuth consent screen is rendered by its Account Portal.** If the
  Account Portal is disabled for the instance (ours returns 403), Clerk has
  nowhere to render consent and silently redirects to the app's post-sign-in
  URL instead of the callback, so the OAuth flow is dropped with no error. Turn
  the consent screen off on the OAuth application.
- **Clerk's `/oauth/authorize` validates nothing on the first hop.** It 302s to
  `/oauth/authorize/continue` and checks parameters there, behind a session. A
  `302` on the first hop is *not* evidence the parameters are accepted —
  probing with a deliberately invalid `prompt` still returns `302`. Get the
  real reason from `error_description` on the failed redirect, or Clerk's
  dashboard logs.
- **Account linking needs the local email verified.** Better-Auth refuses to
  link an OIDC identity to an existing account when the local user has
  `email_verified = false`, even for a trusted provider
  (`requireLocalEmailVerified` defaults to true), and returns
  `error=account_not_linked`. Signing in once via magic link or email OTP sets
  the flag; do not relax the option, because an attacker who pre-registers an
  unverified account with someone else's address would otherwise get their
  password credential merged into the real user's account.
- **One-time magic links can be consumed by email link scanners** (e.g. M365
  Safe Links pre-fetching URLs), which burns the token before the recipient
  clicks it. Prefer the 6-digit OTP, or exclude the portal domain from link
  rewriting.
