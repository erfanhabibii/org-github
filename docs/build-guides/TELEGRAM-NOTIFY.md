# Telegram Notification Reusable

Inputs:
- message (required), chat_id (optional), parse_mode (optional), disable_notification (bool), disable_web_page_preview (bool), topic_thread_id (optional)
Secrets:
- TELEGRAM_TOKEN (required), TELEGRAM_CHAT_ID (optional)
Example usage:
```yaml
permissions:
  contents: read

jobs:
  notify:
    uses: <ORG>/.github/.github/workflows/reusable-telegram-notify.yml@main
    with:
      message: "Hello from ${{ github.repository }}"
    secrets:
      TELEGRAM_TOKEN: ${{ secrets.TELEGRAM_TOKEN }}
      TELEGRAM_CHAT_ID: ${{ secrets.TELEGRAM_CHAT_ID }}
```
