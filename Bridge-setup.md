## Requirements
* Python 3.5 or higher with `pip` and `virtualenv`
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))
* Telegram app ID and hash (get from [my.telegram.org](https://my.telegram.org/apps))
* If installing optional dependencies:
  * `cryptg` and `lxml` require `python3-dev` or equivalent package and a C compiler (`build-essential` in Debian)
  * `lxml` also requires `libxml2-dev` and `libxslt-dev`
  * If you want to use an existing `ffmpeg` installation for `moviepy`, set the `FFMPEG_BINARY` environment variable before starting the bridge. If it's not set, a ffmpeg binary will be downloaded automatically.

## Production setup
0. Create a directory for the bridge.
1. Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .`
   2. Activate with `source ./bin/activate`
2. Install the bridge with `pip install --upgrade https://github.com/tulir/mautrix-telegram/tarball/master#egg=mautrix_telegram[all]`
   * If you don't want optional dependencies, you can remove the `[all]` at the end of the URL.
3. Copy `example-config.yaml` to `config.yaml`.
4. Update the config to your liking.
5. Generate the appservice registration with `python -m mautrix_telegram -g`.
   You can use the `-c` and `-r` flags to change the location of the config and registration files.
   They default to `config.yaml` and `registration.yaml` respectively.
6. Add the path to the registration file to your synapse `homeserver.yaml` under `app_service_config_files`.
7. Create the database with `alembic upgrade head`. If you have a custom config path, use `alembic -x config=/path/to/config.yaml upgrade head`
8. Run the bridge `python -m mautrix_telegram`.

### Upgrading
1. Run the bridge install command again (install step #2).
2. Update the database with the command in install step #7.

## Development setup
0. Clone the repository.
1. _Optional, but strongly recommended:_ Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .venv`
   2. Activate with `source .venv/bin/activate`
2. Install dependencies with `pip install -r requirements.txt`
   * Optionally, add `-r optional-requirements.txt` at the end to include them
3. Continue from step #3 of production setup.

### Upgrading
1. Pull changes from Git.
2. Update dependencies with `pip install --upgrade -r requirements.txt`.
   * If you installed optional dependencies, include `-r optional-requirements.txt` again to update them too.
3. Update the database with the command in install step #7.