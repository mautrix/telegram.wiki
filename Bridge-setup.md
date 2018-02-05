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
3. Download [example-config.yaml](https://github.com/tulir/mautrix-telegram/blob/master/example-config.yaml) and save it as `config.yaml`.
4. Update the config to your liking.
5. Generate the appservice registration with `python -m mautrix_telegram -g`.
   You can use the `-c` and `-r` flags to change the location of the config and registration files.
   They default to `config.yaml` and `registration.yaml` respectively.
6. Run the bridge `python -m mautrix_telegram`.

### Upgrading
Just run the bridge install command again.

## Development setup
0. Clone the repository.
1. _Optional, but strongly recommended:_ Set up a virtual environment (see step #1 of production setup).
2. Install dependencies with `pip install -r requirements.txt`
3. Copy `example-config.yaml` to `config.yaml`
4. Continue from step #4 of production setup

### Upgrading
1. Pull changes from Git
2. Update dependencies with `pip install --upgrade -r requirements.txt`