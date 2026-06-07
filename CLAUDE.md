<!-- claude-backend:generated:start -->
# GitHubAppManager

## Overview

- **Files**: 9 (.py (7), .md (2))
- **Entry points**: `github_app_manager.py`, `smoke_test.py`, `test_install_flow.py`
- **Dependencies**: requests, urllib3, certifi, charset-normalizer, idna, pyinstaller, pywin32
- **Key files**: `README.md`, `requirements.txt`, `.gitignore`

## Structure

```
gab/  (4 files)
```

## Conventions

- Type hints are used on some functions
- Prefer f-strings for string formatting
- Uses print() for output (consider migrating to logging)
- Absolute imports preferred

## Modules

- `gab/credentials.py` -- Store GitHub PAT in the OS keyring (Windows Credential Manager, macOS Keychain, Linux Secret Service)
- `gab/git_clone.py` -- Build git command lines for GitHub HTTPS without putting the token in the clone URL
- `gab/zip_safe.py` -- Safe archive extraction: blocks zip slip and unsafe tar paths
- `github_app_manager.py`
- `smoke_test.py` -- Non-GUI smoke test for GitHub App Manager — run: py -3 smoke_test.py [entry]
- `test_install_flow.py` -- End-to-end install test (headless). Clones a tiny public repo, verifies, uninstalls [entry]

<!-- claude-backend:generated:end -->
