The optional dependencies can be enabled separately by replacing `[all]` with a comma-separated list of the pip extra names (e.g. `[better_formatter,fast_crypto]`)

| pip extra name      | Required packages | Description                                                        |
|---------------------|-------------------|--------------------------------------------------------------------|
| † `highlight_edits` | lxml              | Highlight the edited parts of messages.                            |
| `better_formatter`  | lxml              | A better lxml etree-based formatter for Matrix->Telegram messages. |
| `fast_crypto`       | cryptg            | Uses native code for Telegram crypto stuff instead of pure Python. |
| `webp_convert`      | Pillow            | WebP <-> PNG conversion for stickers.                              |
| `hq_thumbnails`     | moviepy (numpy)   | High quality thumbnails for Telegram->Matrix gifs and videos.      |

† Also needs to be enabled in config