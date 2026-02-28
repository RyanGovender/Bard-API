# CLAUDE.md

## Project Overview

**bardapi** is a Python package that provides an unofficial API wrapper for Google Bard, enabling developers to interact with Google Bard through browser cookie authentication (`__Secure-1PSID`). It supports text queries, image-based queries, text-to-speech, conversation export, and code export to Repl.it.

- **Package name**: `bardapi`
- **Version**: 0.1.33
- **License**: MIT
- **Python**: >= 3.6
- **PyPI**: `pip install bardapi`

## Repository Structure

```
Bard-API/
├── bardapi/                  # Main package source
│   ├── __init__.py           # Package exports, version, public API
│   ├── core.py               # Bard class - synchronous API client (primary)
│   ├── core_async.py         # BardAsync class - async API client (httpx)
│   ├── core_cookies.py       # BardCookies / BardAsyncCookies - multi-cookie auth variants
│   ├── chat.py               # ChatBard class - interactive CLI chatbot
│   ├── constants.py          # SESSION_HEADERS, IMG_UPLOAD_HEADERS, ALLOWED_LANGUAGES
│   └── utils.py              # Helpers: extract_links, upload_image, extract_bard_cookie, max_token, max_sentence
├── translate_to/             # Alternate translation implementations (reference/experimental)
│   ├── asyncio_core.py
│   └── core_async.py
├── scripts/                  # Comparison notebooks (OpenAI, Microsoft, Google) + multi-language ports
├── documents/                # Extended README docs (README_DEV.md, README_FAQ.md)
├── assets/                   # Images used in README
├── main.py                   # CLI entry point: runs ChatBard interactive loop
├── setup.py                  # Package build/install configuration
├── requirements.txt          # Runtime dependencies
├── func_test.ipynb           # Manual functional test notebook
├── .github/workflows/ci.yaml # CI pipeline
└── .gitignore
```

## Key Classes and Architecture

| Class | Module | HTTP Client | Auth Method |
|---|---|---|---|
| `Bard` | `core.py` | `requests` (sync) | Single `__Secure-1PSID` token |
| `BardAsync` | `core_async.py` | `httpx` (async, HTTP/2) | Single `__Secure-1PSID` token |
| `BardCookies` | `core_cookies.py` | `requests` (sync) | Multiple cookies dict |
| `BardAsyncCookies` | `core_cookies.py` | `httpx` (async, HTTP/2) | Multiple cookies dict |
| `ChatBard` | `chat.py` | `requests` (via Bard) | Token or browser extraction |

**Inheritance**: `BardCookies` extends `Bard`; `BardAsyncCookies` extends `BardAsync`; `ChatBard` extends `Bard`.

**Core flow**: All classes follow the same pattern:
1. Initialize with token/cookies → create HTTP session → fetch `SNlM0e` CSRF token from `bard.google.com`
2. `get_answer(input_text)` → POST to Bard's StreamGenerate endpoint → parse nested JSON response → return structured dict
3. Optional translation via `deep_translator` (unofficial) or `google-cloud-translate` (official API key)

## Dependencies

Runtime (from `requirements.txt` / `setup.py`):
- `requests` - Sync HTTP client
- `httpx[http2]>=0.20.0` - Async HTTP client with HTTP/2
- `deep_translator` - Unofficial translation (GoogleTranslator)
- `google-cloud-translate` - Official Google Cloud Translation API
- `browser_cookie3` - Extract cookies from installed browsers
- `colorama` - Terminal color output (ChatBard)
- `langdetect` - Language detection for auto-translation

## Development Workflow

### Install

```bash
pip install .
# or for development:
pip install -e .
```

### Code Formatting

This project uses **Black** for code formatting. The CI pipeline enforces it.

```bash
pip install black
black .           # Format all files
black . --check   # Check without modifying (CI mode)
```

### CI Pipeline

Defined in `.github/workflows/ci.yaml`. Runs on push/PR to `main`:
1. **Black formatting check** - `black . --check`
2. **Install check** - `pip install .`

Uses Python 3.9 on ubuntu-latest.

### Testing

There is no automated test suite. `func_test.ipynb` contains manual functional tests that require valid Bard cookies to run. Any new test files should be placed in a `tests/` directory if created.

## Coding Conventions

- **Formatter**: Black (enforced in CI)
- **Type hints**: Used via `typing.Optional` on method signatures
- **Docstrings**: Google-style docstrings with Args/Returns/Raises sections
- **Imports**: Standard library first, then third-party, then local (`bardapi.*`)
- **Error handling**: Raises `Exception` with descriptive messages for auth/API failures
- **Return format**: API methods return `dict` with standardized keys (`content`, `conversation_id`, `response_id`, `factuality_queries`, `text_query`, `choices`, `links`, `images`, `program_lang`, `code`, `status_code`)

## Environment Variables

| Variable | Purpose |
|---|---|
| `_BARD_API_KEY` | Default Bard API token (`__Secure-1PSID` cookie value) |
| `_BARD_API_LANG` | Default language for translation |
| `_BARD_API_TIMEOUT` | Default timeout (used by ChatBard) |

## Important Notes for Contributors

- Cookie values (`__Secure-1PSID`) must end with a `.` character - the code validates this
- The `SNlM0e` CSRF token is fetched fresh from `bard.google.com` on initialization (sync) or per-request (async)
- Request IDs (`_reqid`) auto-increment by 100000 after each API call
- Image upload goes to `content-push.googleapis.com` with a hardcoded authorization key (see `constants.py`)
- The `ALLOWED_LANGUAGES` set (`en`, `ko`, `ja` and their full names) determines whether translation is applied - languages in this set are passed directly to Bard without translation
- The `run_code=True` option uses `exec()` to execute Python code from Bard responses - use with caution
