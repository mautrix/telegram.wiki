## Requirements
* Python 3.5 or higher with `pip` and `virtualenv`
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))
* Telegram app ID and hash (get from [my.telegram.org](https://my.telegram.org/apps))

## Production setup
**N.B. This setup guide has not been tested. You might want to use the development setup instead**

0. Create a directory for the bridge.
1. Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .venv`.
   2. Activate with `source .venv/bin/activate`.
2. Install the bridge with `pip install --upgrade https://github.com/tulir/mautrix-telegram/tarball/master`.
   * If you're using Python 3.5, use the `python3.5` branch instead of `master`.
3. Download [example-config.yaml](https://github.com/tulir/mautrix-telegram/blob/master/example-config.yaml) and save it as `config.yaml`.
4. Figure out how to get `alembic.ini` to the right place.
5. Update the config to your liking. If you change the database URI, you might also need to change it in `alembic.ini`
6. Generate the appservice registration with `python -m mautrix_telegram -g`.
   You can use the `-c` and `-r` flags to change the location of the config and registration files.
   They default to `config.yaml` and `registration.yaml` respectively.
7. Run the bridge `python -m mautrix_telegram`.
8. Initialize Alembic with `alembic upgrade head`.

### Upgrading
1. Run the bridge install command again (install step #2).
3. Update the database with `alembic upgrade head`

## Development setup
0. Clone the repository.
   * If you're using Python 3.5, use the `python3.5` branch instead of `master`.
1. _Optional, but strongly recommended:_ Set up a virtual environment (see step #1 of production setup).
2. Install dependencies with `pip install -r requirements.txt`
3. Copy `example-config.yaml` to `config.yaml`
4. Continue from step #4 of production setup

### Upgrading
1. Pull changes from Git
2. Update dependencies with `pip install --upgrade -r requirements.txt`
3. Update the database with `alembic upgrade head`