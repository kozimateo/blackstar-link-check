# Black Star · Link Check

Inspect a URL before you follow it. Link Check traces redirects, examines domains and explains the signals behind its trust score.

![Running Black Star · Link Check interface](docs/interface.webp)

## Run locally

Use Python 3.12. Create and activate a virtual environment in the repository folder.

```sh
python -m pip install -r requirements.txt
python run.py
```

Open [127.0.0.1:8090](http://127.0.0.1:8090/). Stop the server with Ctrl+C before starting another tool on this port. Keep the server on loopback.

## Using Link Check

Paste a public HTTP or HTTPS address and select **Check**. Expand the reasons before deciding whether to visit. **Save local result** creates a report link valid on this machine for seven days.

## Data and limitations

The checker contacts the submitted site and public data providers. Avoid URLs with credentials or private tokens. Missing threat feeds reduce coverage. A high score does not guarantee safety.

## Browser check

The API rejects a loopback URL. To run the included check, install the test dependencies in a clean environment after the steps above and stop the app first.

```sh
python -m pip install playwright
python -m playwright install chromium
python test_browser.py
```

[Black Star suite](https://github.com/kozimateo/blackstar) · [AGPL-3.0](LICENSE)
