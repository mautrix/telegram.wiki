Support for using a bot to transmit messages is planned ([#4](https://github.com/tulir/mautrix-telegram/issues/4)), but not yet implemented. Therefore, every user using the bridge must be logged in.

## Logging in
As logging in requires you to send the phone code and possibly also your 2FA password, make sure to run the commands in a management room (i.e. a room with no other users than you and the appservice bot)

1. Start the login process with `login`.
2. The bot should tell you to use the web interface or login in-Matrix. If you have enabled both login modes in the config, the bot will give you both options.

### In-Matrix login
3. Send your phone number to the room.
4. The bot should prompt you to send your auth code to the room: send it once it does.
5. If you have two-factor authentication enabled, again wait for the prompt and then send your password to the room.


### Web login
3. Click the link sent by the bot, enter your phone number and click "Request code".
4. Enter your code and click "Sign in".
5. If you have two-factor authentication enabled, enter your password and click "Sign in" again.

---

6. If all went well, the bot should inform you of a successful login and the bridge should start creating portal rooms for all your Telegram groups and invite you to them. The bridge won't automatically create rooms for private chats: see "Private messages" at the bottom of [Creating and managing chats](https://github.com/tulir/mautrix-telegram/wiki/Creating-and-managing-chats#private-messages)

## Registering
As with login, you shouldn't register in a room with other users. Registering via the web UI is not currently possible.

**Registration has not been tested, but it should work like this:**

1. Request a Telegram auth code with `register <phone number> <full name for Telegram>`
2. The bot should prompt you to send your auth code to the room: send it once it does.
3. The bot should inform you of a successful registration, after which you can join groups with your own name or start private chats.

## Logging out
Simply run the `logout` management command.