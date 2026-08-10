# Privacy and publication boundary

The public repository contains reusable reasoning patterns, not private
operational data.

## Allowed

- Relative-path templates.
- Sanitized examples.
- Public documentation links used to demonstrate structure.
- Generic quality gates and workflow rules.
- Placeholders such as [SOURCE_URL], [CREATOR], and [ACCOUNT_NAME].

## Excluded

- Local absolute paths.
- Phone numbers, email addresses, access tokens, cookies, and account IDs.
- Private account memory or unpublished business information.
- Raw video, audio, project files, or large image collections.
- Platform footage whose permission is not confirmed.
- Anything that would let a reader impersonate or access an account.

## Before publishing a new case

1. Replace local paths with relative paths.
2. Replace private identities with role labels.
3. Remove raw media and keep only a description or permitted public link.
4. Check every claim and source URL.
5. Run a text scan for secrets and personal data.
6. Re-read the case as a new user with no access to the original workspace.
