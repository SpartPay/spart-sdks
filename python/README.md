# spart-sdk

Spart webhook signature verification for Python. Standard library only.

## Install

This package isn't published on PyPI yet. Install v0.1.0 from Git:

```bash
pip install "git+https://github.com/SpartPay/spart-sdks.git@9a98df50f46db61314578ce03d567767049ff0a2#subdirectory=python"
```

## Usage

```python
from spart_sdk import SignatureVerifier

verifier = SignatureVerifier(os.environ["SPART_WEBHOOK_SECRET"])

# raw_body MUST be the exact request bytes, read BEFORE JSON parsing.
# Flask: request.get_data()
if not verifier.verify(raw_body, request.headers.get("X-Spart-Signature", "")):
    return "invalid signature", 401
```
