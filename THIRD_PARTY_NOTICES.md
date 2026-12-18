# Third-party notices

This project is an independent Android wrapper and is not affiliated with or
endorsed by Flowseal, Chaquopy or Telegram.

## Original proxy core

The app incorporates the MIT-licensed `proxy` package from
**Flowseal/tg-ws-proxy v1.12.0**, including an Android AES-CTR implementation
branch. The copyright notice and license text are in
`LICENSE-Flowseal.txt`.

## Build/runtime components

The APK embeds or is built with the following upstream components:

| Component | License | Upstream |
|---|---|---|
| Chaquopy 17.2.0 | MIT | https://github.com/chaquo/chaquopy |
| CPython 3.11 | PSF License | https://www.python.org/ |
| OpenSSL | Apache-2.0 | https://www.openssl.org/ |
| SQLite | Public domain | https://www.sqlite.org/ |
| httpx | BSD-3-Clause | https://github.com/encode/httpx |
| httpcore | BSD-3-Clause | https://github.com/encode/httpcore |
| h11 | MIT | https://github.com/python-hyper/h11 |
| h2 / hpack / hyperframe | MIT | https://github.com/python-hyper |
| anyio | MIT | https://github.com/agronholm/anyio |
| idna | BSD-3-Clause | https://github.com/kjd/idna |
| certifi | MPL-2.0 | https://github.com/certifi/python-certifi |
| typing_extensions | PSF-2.0 | https://github.com/python/typing_extensions |

Full license texts for the Python packages listed above are included in
`THIRD_PARTY_LICENSES.txt`. License texts for the toolchain and runtime
components are available at the upstream links listed above.

The Android wrapper was written for this project. Its source code is not
distributed in this repository.
