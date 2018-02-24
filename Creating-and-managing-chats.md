## Group chats and channels
### Creating portals from Matrix
Portal rooms should be created when:
1. The bridge is (re)started
2. The user logs in to Telegram
3. A message or an invite is received in the Telegram chat

If a portal room is somehow broken, you can tell the bridge to forget it using the command `deleteportal`. The portal room will be recreated when one of the conditions above is fulfilled.

### Using a bot for unauthenticated users
Since v0.2.0, the bridge supports using a Telegram bot to relay messages for unauthenticated users. Setting up the bot is simple: simply add the bot token to the config (`telegram` → `bot_token`). After that, you can use the `ping-bot` command to check the status of the bot. To activate the bot, simply invite it to the Telegram chat like any other user.

#### Creating portals from Telegram
You can also create portals from Telegram if you have the relay bot set up. Simply invite the relay bot to your Telegram chat and use the `/portal` command. If the chat is public, the bot should create the portal and reply with a room alias. If the chat is private, you'll need to invite Matrix users manually with `/invite <mxid>`.

### Matrix ⟷ Telegram mappings
Most Matrix actions are mapped to their Telegram counterparts. Inviting and kicking are mapped as-is. Joining rooms will also be mapped as-is once joining with room aliases is supported.

Basic power level bridging is implemented. However, there may be some issues that require restarting the bridge to properly sync the power levels. Also, the power level requirements are currently hardcoded as follows:

* **Normal groups**
  * PL 0 = normal user
  * PL 50 = admin
  * PL 95 = creator
* **Supergroups and channels**
  * PL 0 = normal user
  * PL 50 = moderator (i.e. admin who can't add other admins)
  * PL 75 = admin
  * PL 95 = creator

## Private messages
### Creating portals
There are three ways to create private chat portals:
1. Create a room and invite the Matrix puppet of the Telegram user. The puppet should join and send confirmation of the portal creation.
2. Use the `pm` command.
3. Send or receive a message on another Telegram client.

### Matrix ⟷ Telegram mappings
Most non-messaging Matrix actions are ignored in private chat portals. However, Leaving the portal will cause the portal room to be cleaned up and forgotten.

## Bot commands
Initiating chats with bots is no different from initiating chats with real Telegram users.

The bridge does not yet support Matrix->Telegram bot command translation, which means that you'll probably have to escape the slash at the beginning of commands: `\/command`.

Please note that when messaging a bot for the first time, it may expect you to run `/start` first. The bridge does not do this automatically.