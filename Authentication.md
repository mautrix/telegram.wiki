Support for using a bot to transmit messages is planned ([#4](https://github.com/tulir/mautrix-telegram/issues/4)), but not yet implemented. Therefore, every user using the bridge must be logged in.

## Logging in
As logging in requires you to send the phone code and possibly also your 2FA password, make sure to run the commands in a management room (i.e. a room with no other users than you and the appservice bot)

1. Request a Telegram auth code with `login <phone number>`.
2. The bot should prompt you to send your auth code to the room: send it once it does.
3. If you have two-factor authentication enabled, again wait for the prompt and then send your password to the room.
4. If all went well, the bot should inform you of a successful login and the bridge should start creating portal rooms for all your Telegram groups and invite you to them.

Please note that creating portal rooms may take a while if there are a lot of users who the bridge hasn't encountered before: Synchronizing Telegram user/chat metadata like avatars is not (yet) asynchronous.

## Registering
As with login, you shouldn't register in a room with other users.

**Registration is not yet implemented, but once it is, it should go something like this:**

1. Request a Telegram auth code with `register <phone number>`
2. The bot should prompt you to send your auth code to the room: send it once it does.
3. The bot should inform you of a successful registration, after which you can join groups with your own name or start private chats.

## Logging out
Simply run the `logout` management command.

Please note that the bridge does not currently handle logging out very well: It does not automatically kick you from portal rooms or clean up unused portal rooms after logout.