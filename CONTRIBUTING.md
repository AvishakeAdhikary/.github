# Contributing

Thanks for wanting to help. These repositories are maintained by one person, so small, focused
changes land fastest.

## Before you start

- **Bugs**: open an issue with the bug template: what you did, what you expected, what happened,
  and your browser or OS.
- **Ideas and larger changes**: open an issue first, so we can agree on the approach before you
  spend time on it.
- **Security problems**: never in a public issue; see [SECURITY.md](SECURITY.md).

## Making a change

1. Fork the repository and create a branch from `main`.
2. Read the repository's `README.md` and `AGENTS.md`: they list the commands and the checks.
3. Keep the change focused: one fix or feature per pull request.
4. Run the repository's checks before you push (usually `npm run lint`, `npm run build` and
   `npm test`). Every repository keeps the browser console silent and `npm audit` at zero.
5. A bug fix comes with a test that fails without it.
6. Open the pull request and describe what changed and why. Screenshots help for anything visual.

## Style

- The look follows the [design language](https://github.com/AvishakeAdhikary/design-language):
  use its tokens and components, not new colours or fonts.
- Facts about the author (dates, roles, metrics) come from the knowledge base and are not edited
  in the sites. If one is wrong, open an issue instead.
- Motion is full by default; anything animated must also work with reduced motion.

## Licence

By contributing you agree that your contribution is licensed under the repository's licence
(MIT unless the repository says otherwise).

Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).
