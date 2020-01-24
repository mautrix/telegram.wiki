_New in version 0.2.0_

The bridge supports using a Telegram bot to relay messages for unauthenticated users, allowing Matrix users who are not logged into their Telegram account to chat with Telegram users.

## Setup
0. If you haven't yet, [create a new bot on Telegram](https://core.telegram.org/bots) by chatting with [@BotFather](https://t.me/BotFather) on Telegram. Make sure you disable [privacy mode](https://core.telegram.org/bots#privacy-mode) using BotFather's `/setprivacy` command in order to allow the bot to read messages in groups.
1. Configure the bridge to use the bot you created by setting the token you got from BotFather in the `telegram` → `bot_token` field in the bridge's config.
2. Restart the bridge and check status with the `!tg ping-bot` command on Matrix.
3. Invite the relaybot to groups where you want it to bridge messages from unauthenticated Matrix users. If you're logged in to the bridge, you can use `!tg ping-bot`, click the user pill and click invite directly. If not, you can add the bot on the Telegram side.

## Creating relaybot portals from Telegram
You can also create portals from Telegram if you have the relay bot set up and have allowed creating portals from telegram in the config (`bridge` → `relaybot` → `authless_portals`). Simply invite the relay bot to your Telegram chat and use the `/portal` command. If the chat is public, the bot should create the portal and reply with a room alias. If the chat is private, you'll need to invite Matrix users manually with `/invite <mxid>`.

## Membership events
By default, the relaybot will bridge membership events. This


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