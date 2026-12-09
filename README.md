# Telegram Channel Join Date Extractor

A small command-line script that signs in to your Telegram account and exports the channel and supergroup dialogs it finds. It writes timestamped CSV and text reports to `data/`. Both contain names and dates. The CSV also includes a public link when a username is available.

The script uses the date supplied by Telegram. For a channel or supergroup where you are no longer a member, Telegram can return its creation date. [Telegram channel date field](https://core.telegram.org/constructor/channel)

## Requirements

Python 3.12, Pipenv, a Telegram user account, and a Telegram API application.

## Run

Create a `.env` file in the repository root with `API_ID` and `API_HASH` from your Telegram application. [Telegram API application setup](https://core.telegram.org/api/obtaining_api_id)

```sh
pipenv sync
pipenv run python main.py
```

Follow Telegram's prompts on the first run. A local session under `.cache/` is reused for later exports.

## Status

Standalone script. Each run scans the dialogs visible to the signed-in account.

## Licence

Proprietary. All rights reserved. No licence is granted; see [LICENSE](LICENSE).
