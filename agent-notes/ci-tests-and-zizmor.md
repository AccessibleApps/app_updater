# CI: macOS tests and workflow audit

Goal: Run the whole test suite on macOS as well as Windows, and audit the workflows with zizmor.

Plan: "improve CI for the packages you can with your own prs and merge them"

- [x] Add the zizmor job and Dependabot cooldown; check with `uvx zizmor@1.33.1 --no-online-audits -- .`. Done when it reports no findings. Evidence: "No findings to report".
- [x] Add the macOS job and make the tests runnable there; check with `uv run --frozen --all-groups --python 3.13 pytest`. Done when the suite passes on Windows. Evidence: 70 passed, 2 skipped.
- [x] Show the mocked Windows tests need the win32api stand-in; check with `python -m pytest -k "execute_bootstrap_windows or flow_windows or password_protected_zip"` in a copy without pywin32. Done when they fail without the fixture and pass with it. Evidence: 3 failed before, all passed after.
- [x] Commit the macOS job with `git commit`. Done when `git status --short` is empty. Evidence: empty after the commit.
- [ ] Watch the hosted run with `gh pr checks --watch` once the PR is open. Done when both macOS jobs and the zizmor job pass.

State: Workflow and tests changed. Nothing has run on macOS yet.

Decisions and why: The macOS job uses the same locked commands as Windows, on Python 3.8 (lowest declared) and 3.13 (newest stable version the pinned uv offers). Lint, types and build stay on Windows.

Surprises: The lock installs pywin32 only on Windows, so tests that patch win32api need a stand-in elsewhere. On macOS extraction uses ditto, so an invalid archive raises CalledProcessError, not BadZipFile. How ditto treats an empty archive is unknown; test_extract_empty_zip may fail on macOS. zizmor's online audits are blocked by the local firewall and first run in hosted CI.

Next step: Open the PR and read the macOS results, starting with test_extract_empty_zip.
