_New in version 0.7.0_

The "manhole" allows server administrators to access a Python shell on a running bridge. This is a very powerful mechanism for administration and debugging.

To enable it, set `manhole` -> `enabled` to `true` in the config and restart the bridge. After that, use the `open-manhole` management command as an admin user.

When the manhole is open, you can open a connection with `nc -NU /var/tmp/mautrix-telegram.manhole`. Optionally, install `rlwrap` and use `rlwrap nc` instead of `nc` to get a nicer prompt.

If you're running the bridge in Docker, you need to `apk install netcat-openbsd` to be able to use the `-U` flag. `rlwrap` isn't available in Alpine. Alternatively, you can mount the socket to the host and connect with the host's netcat and rlwrap.

To close the connection, use `ctrl+C` or `exit()`. To close the manhole, use the `close-manhole` management command or use `bridge.manhole.close()` inside the manhole.

Inside the manhole, `bridge` refers to the main class instance. Refer to the source code to see how everything works.