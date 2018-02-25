## Requirements
* Python 3.5 or higher with `pip` and `virtualenv`
* Python 3 development headers (`python3-dev` on Debian-based distros) or equivalent to compile `cryptg`
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))
* Telegram app ID and hash (get from [my.telegram.org](https://my.telegram.org/apps))

## Production setup
0. Create a directory for the bridge.
1. Set up a virtual environment.
   1. Create with `virtualenv -p /usr/bin/python3 .`.
   2. Activate with `source ./bin/activate`.
2. Install the bridge with `pip install --upgrade https://github.com/tulir/mautrix-telegram/tarball/master`.
   * Since the pip devs don't know that deprecating features happens after releasing an alternative, you'll need to install Telethon separately (with `pip install --upgrade <url>`)
      * For Python 3.6 and up, install `https://github.com/LonamiWebs/Telethon/tarball/731a2956df632b10ecbbaf615cdf5eee49a4dc89#egg=Telethon` 
      * For Python 3.5, install `https://github.com/tulir/Telethon/tarball/b050a5360a6b465943505d6ab9fdec6f96acb8b4#egg=Telethon`
3. Copy `example-config.yaml` to `config.yaml`
4. Update the config to your liking. If you change the database URI, you might also need to change it in `alembic.ini`
5. Generate the appservice registration with `python -m mautrix_telegram -g`.
   You can use the `-c` and `-r` flags to change the location of the config and registration files.
   They default to `config.yaml` and `registration.yaml` respectively.
6. Add the path to the registration file to your synapse `homeserver.yaml` under `app_service_config_files`
7. Create the database with `alembic upgrade head`. It's important to use `alembic` to create the database so that you won't have to mess with manual database updates later.
8. Run the bridge `python -m mautrix_telegram`.

### Upgrading
1. Run the bridge install command again (install step #2).
2. Update the database with `alembic upgrade head`.

## Development setup
0. Clone the repository.
1. _Optional, but strongly recommended:_ Set up a virtual environment (see step #1 of production setup).
2. Install dependencies with `pip install -r requirements/default.txt`
   * If you're using Python 3.5, use `3.5.txt` instead of `default.txt`.
3. Continue from step #3 of production setup

### Upgrading
1. Pull changes from Git
2. Update dependencies with `pip install --upgrade -r requirements/default.txt` (again `3.5.txt` for Python 3.5)
3. Update the database with `alembic upgrade head`