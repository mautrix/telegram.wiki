## Requirements
* Python 3.5 or higher with `pip` and `virtualenv`
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))
* Telegram app ID and hash (get from [my.telegram.org](https://my.telegram.org/apps))
* If installing optional dependencies:
  * `cryptg` and `lxml` require `python3-dev` or equivalent package and a C compiler (`build-essential` in Debian)
  * `lxml` also requires `libxml2-dev` and `libxslt-dev`
  * ~~`moviepy` requires `ffmpeg` or equivalent package. Can also be downloaded by running `import imageio; imageio.plugins.ffmpeg.download()` in Python after installing `moviepy`.~~ Apparently moviepy [now automatically downloads ffmpeg](https://github.com/Zulko/moviepy/commit/b8fcf456d462238ab805c2604dfb9ae5b34f25ef) even if it was installed via the package manager. If you still want to use another ffmpeg binary, set the `FFMPEG_BINARY` environment variable.


## Production setup
0. Create a directory for the bridge.
1. Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .`
   2. Activate with `source ./bin/activate`
2. Install the bridge with `pip install --upgrade https://github.com/tulir/mautrix-telegram/tarball/master#egg=mautrix_telegram[all]`
   * For Python 3.5, you'll need to use the `--process-dependency-links` flag. The warnings related to that are normal, since the pip devs don't know that deprecating features happens after releasing an alternative.
   * If you don't want optional dependencies, you can remove the `[all]` at the end of the URL.
3. Copy `example-config.yaml` to `config.yaml`.
4. Update the config to your liking. If you change the database URI, you might also need to change it in `alembic.ini`
5. Generate the appservice registration with `python -m mautrix_telegram -g`.
   You can use the `-c` and `-r` flags to change the location of the config and registration files.
   They default to `config.yaml` and `registration.yaml` respectively.
6. Add the path to the registration file to your synapse `homeserver.yaml` under `app_service_config_files`.
7. Create the database with `alembic upgrade head`.
8. Run the bridge `python -m mautrix_telegram`.

### Upgrading
1. Run the bridge install command again (install step #2).
2. Update the database with `alembic upgrade head`.

## Development setup
0. Clone the repository.
1. _Optional, but strongly recommended:_ Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .venv`
   2. Activate with `source .venv/bin/activate`
2. Install dependencies with `pip install -r requirements/default.txt`
   * If you're using Python 3.5, use `3.5.txt` instead of `default.txt`.
   * Optionally, install extra dependencies from `requirements/optional.txt`
3. Continue from step #3 of production setup.

### Upgrading
1. Pull changes from Git.
2. Update dependencies with `pip install --upgrade -r requirements/default.txt` (again `3.5.txt` for Python 3.5).
   * If you installed optional dependencies, update them too.
3. Update the database with `alembic upgrade head`