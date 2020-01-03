_New in version 0.2.0_

The bridge supports using a Telegram bot to relay messages for unauthenticated users, allowing matrix users who are not on Telegram to chat with Telegram users.

## Creating relaybots from matrix
If you haven't yet, [create a new bot on Telegram](https://core.telegram.org/bots).

To do this is, start a chat with Telegram's “BotFather” master bot and ask it to create a bot for you:
`pm botfather`

then follow its instructions. Make note of the HTTP API token it returns.

Next, configure the bridge to use the bot: in `config.yaml`, simply add the bot token BotFather gave you to the `telegram` → `bot_token` configuration. Restart mautrix-telegram to use the updated configuration.

After that, you can use the `ping-bot` command to check the status of the bot.

To activate the bot, simply invite it to the Telegram chat like any other user. The `ping-bot` command replies with the bot user pill, so you can easily click that and click invite in Riot.

Note that you need to disable [privacy mode](https://core.telegram.org/bots#privacy-mode) on the relaybot in order for it to be able to read all messages on Telegram. You can do this by using the `/setprivacy` command of the BotFather telegram bot.

## Creating relaybot portals from Telegram
You can also create portals from Telegram if you have the relay bot set up and have allowed creating portals from telegram in the config (`bridge` → `relaybot` → `authless_portals`). Simply invite the relay bot to your Telegram chat and use the `/portal` command. If the chat is public, the bot should create the portal and reply with a room alias. If the chat is private, you'll need to invite Matrix users manually with `/invite <mxid>`.

## Commands
| Command              | Usage                                                         |
|----------------------|---------------------------------------------------------------|
| **/invite** [_mxid_] | Invite a Matrix user to the portal room.                      |
| **/portal**          | Create the portal if it does not exist and get the join info. |
| **/id**              | Get the prefixed ID of the chat that can be used with `!tg bridge` and `!tg filter` in Matrix |

If you have your own Telegram bot for the bridge, you can copy this to the `/setcommands` BotFather command:
```
invite - Invite a Matrix user to the portal room.
portal - Create the portal if it does not exist and get the join info.
id - Get the prefixed ID of the chat that can be used with `!tg bridge` and `!tg filter` in Matrix
```