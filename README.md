# ci-debug-demo

Small Python project used to demonstrate debugging a GitHub Actions job over SSH.

## Normal CI

`.github/workflows/ci.yml` runs the unit tests on every push.

## Debug session

Run the **Debug** workflow manually (Actions → Debug → Run workflow). It:

1. checks out the repo,
2. runs the unit tests,
3. starts an [upterm](https://upterm.dev) session,
4. publishes the `ssh` command as an issue.

The session is time-boxed to 15 minutes and only exists while the job is running.

> The old `tmate` action no longer works: the public tmate servers were shut down
> in July 2025. upterm is the maintained equivalent.
