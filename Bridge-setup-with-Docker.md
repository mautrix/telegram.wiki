_New in version 0.2.0_

## Requirements
* Docker
* A Matrix homeserver that supports application services (e.g. [Synapse](https://github.com/matrix-org/synapse))
* Telegram app ID and hash (get from [my.telegram.org](https://my.telegram.org/apps))

## Setup
0. Create a directory for the bridge and cd into it.
1. Pull the docker image with `docker pull docker.io/tulir/mautrix-telegram:<version>`. Replace <version> with the version you want to run (e.g. `latest` or `v0.2.0-rc2`).
2. Run the container the first time to have it create a config file for you:
   ```
   docker run --rm -v `pwd`:/data:z docker.io/tulir/mautrix-telegram:<version>
   ```
3. Update the config to your liking. Don't change the database URI if using SQLite.
4. Generate the appservice registration by running the container again, same command as above.
5. Add the path to the registration file to your Synapse's `homeserver.yaml` under `app_service_config_files`. Restart Synapse to apply changes.
6. Run the bridge:
   ```
   docker run --restart unless-stopped -v `pwd`:/data:z docker.io/tulir/mautrix-telegram:<version>
   ```

## Upgrading
1. Pull the new version (setup step 1)
2. Start the new version (setup step 6)