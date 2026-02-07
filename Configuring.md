# Configuring
After deploying your app, some basic configuration for admins and statuses is needed.

## Managing Admins
First, add yourself as an admin by running `ep admins add @user` in your server.

If you don't add yourself as an admin, you won't be able to use admin commands,
and any user that uses that command first can become an admin.

To manage admins, use the following commands:
- `ep admins add @user`
- `ep admins remove @user`
- `ep admins list`

## Managing Statuses
By default, EPH will display a basic status saying "change me".
You should use `ep statuses remove 1` to remove this status from rotation.

EPH will randomly set one of your provided statuses every 2 minutes.

To manage statues, use the following commands:
- `ep statuses add <online/idle/dnd> <status-message>`
- `ep statuses remove <number>`
- `ep statuses list`

## Managing Whitelisted Servers
By default, whitelisted servers is disabled. This means anyone can add your app to any server and use it.

To enable whitelisted servers and whitelist your server, use `ep wls add <your-server-id>`.
Once enabled, EPH will automatically leave non-whitelisted servers when someone tries to add your bot instance.

To manage whitelisted servers, use the following commands:
- `ep wls add <server-id>`
- `ep wls remove <server-id>`
- `ep wls list`