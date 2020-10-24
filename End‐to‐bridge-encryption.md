*New in version 0.8.0*

The bridge can optionally encrypt messages between Matrix users and the bridge to hide messages from the homeserver.

To enable it, first make sure the bridge is installed with the `e2be` [optional dependency](https://github.com/tulir/mautrix-telegram/wiki/Optional-dependencies).

<del>You'll also need to have the [login_shared_secret](https://github.com/tulir/mautrix-telegram/blob/v0.8.0-rc2/mautrix_telegram/example-config.yaml#L162-L167) configured.</del> In more recent versions of the bridge (v0.9.0+, with mautrix-python 0.8.0+), you only need a homeserver with [MSC2778](https://github.com/matrix-org/matrix-doc/pull/2778) support, i.e. Synapse 1.21 or later.

After that, simply enable the option in the config (`bridge` → `encryption`). If you only set `allow: true`, the bridge won't enable encryption on its own, but will work in encrypted rooms. If you set `default: true`, the bridge will automatically enable encryption in new portals.

Note that until [MSC2190](https://github.com/matrix-org/matrix-doc/pull/2190) is implemented, you must use a workaround for encryption to work. **The workaround is applied automatically to newly generated registrations.** Old setups must either regenerate the registration or apply the workaround manually:

1. Change `sender_localpart` in the registration to something else. Any random string will do.
2. Add a new entry in the `users` array for the bridge bot (the previous value of `sender_localpart`). If you used the default `telegrambot`, the result should look something like this:
   ```yaml
   namespaces:
       users:
       - exclusive: true
         regex: '@telegram_.+:your.homeserver'
       - exclusive: true
         regex: '@telegrambot:your.homeserver'
   ```
3. Using the `as_token`, make a call to register the bot user. It's fine if this says the user is already in use.
   ```shell
   $ curl -H "Authorization: Bearer <as_token>" -d '{"username": "telegrambot"}' -X POST https://your.homeserver/_matrix/client/r0/register?kind=user
   ```