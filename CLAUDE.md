# Deck Estimator

The app is one file, `deck-estimator.html`, plus its phone-app files (`manifest.webmanifest`, `sw.js`, `icons/`).
A push to `main` publishes it to https://rlcomeup.github.io/deck-estimator/. The repository is public.

## When a request is finished: commit and push

When a request is finished and its checks pass, commit the app files that changed and push them to `main` on `origin`.
Do this without being asked again. Stage files by name, never with `git add -A` or `git add .`.

- **Push:** files that are directly part of the app: `deck-estimator.html`, `manifest.webmanifest`, `sw.js`, `icons/`,
  `.github/workflows/pages.yml`, and this file.
- **Leave out:** unrelated files, scratch files, test output, and anything holding secrets, keys or client details.
- **Not sure whether a file belongs to the app? Leave it out**, and say so.
- In the reply, name the branch, the files pushed and the changed files left out.

Other sessions may be editing `deck-estimator.html` at the same time. Before writing or committing it, check that it has
not changed since you read it, and merge if it has. Commit only finished, checked work, and never force-push.
