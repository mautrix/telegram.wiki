## Usage
### Production setup
The pip install URLs in the production setup guide include `[all]` at the end by default, which means all optional dependencies will be installed by default.

If you only want specific optional dependencies, replace the `all` with a comma-separated list of the pip extra names (e.g. `better_formatter,fast_crypto`).

If you don't want any optional dependencies, just remove the `[all]`.

### Development setup
To install all optional dependencies, use `pip install --upgrade -r optional-requirements.txt`

To install specific optional dependencies, install the packages listed "Required packages" from the table of optional dependencies below.

### Docker
The docker image contains all optional dependencies. Currently they can't be easily disabled.

## List of optional dependencies
Required packages in parentheses indicate a large dependency of the other packages.

| pip extra name      | Required packages | Description                                                        |
|---------------------|-------------------|--------------------------------------------------------------------|
| †`highlight_edits`  | lxml              | Highlight the edited parts of messages.                            |
| `better_formatter`  | lxml              | A better lxml etree-based formatter for Matrix->Telegram messages. |
| `fast_crypto`       | cryptg            | Uses native code for Telegram crypto stuff instead of pure Python. |
| `webp_convert`      | Pillow            | WebP <-> PNG conversion for stickers.                              |
| `hq_thumbnails`     | moviepy (numpy)   | High quality thumbnails for Telegram->Matrix gifs and videos.      |

† Also needs to be enabled in config

## Notes
* `cryptg` and `lxml` require `python3-dev` or equivalent package and a C compiler (`build-essential` in Debian)
* `lxml` also requires `libxml2-dev` and `libxslt-dev`
* If you want to use an existing `ffmpeg` installation for `moviepy`, set the `FFMPEG_BINARY` environment variable before starting the bridge. If it's not set, a ffmpeg binary will be downloaded automatically.
