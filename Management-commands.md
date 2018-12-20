These commands can be used to interact with the bridge and Telegram in ways not supported by native Matrix actions.

Management commands only work if the bridge bot is in the room. This means that private chat portals do not currently support management commands.

If the room you send the command to does not have users other than you and the bridge bot, you do not have to prefix commands, i.e. you can literally write `help` to get the help message. **If the room has more users, you must use the command prefix (`!tg` by default). For example: `!tg help`.** The command prefix is always allowed even if it's not required.

## Generic bridge commands
| Command    | Usage                                     |
|------------|-------------------------------------------|
| **help**   | Show this help message.                   |
| **cancel** | Cancel an ongoing action (such as login). |

## Authentication
Commands to authenticate with Telegram.

| Command              | Usage                                 |
|----------------------|---------------------------------------|
| **login** [_mxid_]   | Get instructions on how to log in. Admins can use the _mxid_ parameter to log in as another user. |
| **register** <_phone_> <_full name_> | Register to Telegram. |
| **logout**           | Log out from Telegram.                |
| **ping**             | Check if you're logged into Telegram. |

## Initiating chats
Commands to create and join Telegram chats.

| Command                               | Usage |
|---------------------------------------|-------|
| **pm** <_identifier_>                 | Open a private chat with the given Telegram user. _identifier_ is either the internal ID, the username or the phone number of the Telegram user. |
| **join** <_link_>                     | Join a chat with an invite link. _link_ is a complete t.me invite link, e.g. https://t.me/telegram |
| **create** [_type_]                   | Create a Telegram chat of the given type for the current Matrix. _type_ is either `group`, `supergroup` or `channel`. Defaults to `group` |

## Miscellaneous things
| Command                               | Usage                                                    |
|---------------------------------------|----------------------------------------------------------|
| **search** [_-r\|--remote_] <_query_> | Search your contacts or the Telegram servers for users.  |
| **sync** [`chats`\|`contacts`\|`me`]  | Synchronize your chat portals, contacts and/or own info. |
| **ping-bot**                          | Get info of the message relay Telegram bot.              |
| **set-pl** <_level_> [_mxid_]         | Set a temporary power level without affecting Telegram.  |


## Portal management
Commands to manage the Telegram chats linked to portals. These can only be used in portal rooms and will directly affect the Telegram chat linked to the portal.

Most of these commands require some admin privileges in the Telegram chat: The bot will inform you if you do not have sufficient permissions.

| Command                        | Usage |
|--------------------------------|-------|
| **upgrade**                    | Upgrade a normal Telegram group to a supergroup. |
| **invite-link**                | Get a Telegram invite link to the current chat. |
| **delete-portal**              | Remove all users from the current portal room and forget the portal. Only works for group chats; to delete a private chat portal, simply leave the room. |
| **unbridge**                   | Remove puppets from the current portal room and forget the portal. |
| **bridge** [_id_]              | Bridge the current Matrix room to the Telegram chat with the given ID. The ID must be the prefixed version that you get with the `/id` command of the Telegram-side bot. |
| **clean-rooms**                | Clean up unused portal/management rooms. |
| **group-name** <_name_\|`-`>   | Change the username of a supergroup/channel. To disable, use a dash (`-`) as the name. |
| **filter** <`whitelist`\|`blacklist`> <_chat ID_> | Allow or disallow bridging a specific chat. |
| **filter-mode** <`whitelist`\|`blacklist`> | Change whether the bridge will allow or disallow bridging rooms by default. |

<!-- † Not yet in a release -->