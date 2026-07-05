# Question Policy

Use `request_user_input` / AskUserQuestion only when a reasonable assumption would risk wasted work, unsafe behavior, irreversible actions, or a materially wrong result.

## Ask Before Continuing

Ask a batched question when:

- The goal is missing.
- Multiple outcomes are mutually exclusive.
- The requested action could publish, send, delete, expose secrets, spend money, or push to a remote.
- Credentials, private data, or production systems may be touched.
- The user explicitly asked to be consulted for unclear points.

## Do Not Ask

Proceed with a stated assumption when:

- The ambiguity is cosmetic.
- The repo already shows a clear convention.
- The choice can be changed cheaply later.
- The task has a standard, low-risk default.

## Batching Format

Ask at most three questions in one checkpoint. For each question:

- Give a short label.
- Offer two or three concrete choices when possible.
- Put the recommended or safest option first.
- If the tool supports auto-resolution, use it only for non-blocking questions.

After answers arrive, continue without asking again unless a new blocker appears.
