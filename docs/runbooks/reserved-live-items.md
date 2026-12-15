# Reserved Live Items Runbook

This runbook is for the operator of the relay. It covers the reserved live
items of ADR 0001 and their grants (ADR 0017). `README.md` is the full API
reference.

The commands use these values. Change them for your host.

- The relay listens on `http://127.0.0.1:8018`.
- The unit is `musicindex-live-relay.service`.
- The state file is `/var/lib/musicindex-live-relay/reserved-items.sqlite3`.
- The admin header file is `/etc/musicindex-live-relay/admin.header`.

Each section uses the systemd unit. For a relay in Docker Compose, see "The
Docker Compose Form".

## Before You Start

A reserved item needs the admin token. Without `ADMIN_TOKEN`, the reserve,
list and delete routes answer `404 reserved_items_disabled`, and the relay
opens no state file.

Keep each secret out of command arguments and logs. A command argument is
visible to other users in the process list.

1. Make the directory for the admin files:
   `sudo install -d -m 0700 /etc/musicindex-live-relay`
2. Make an empty environment file with mode `0600`:
   `sudo install -m 0600 /dev/null /etc/musicindex-live-relay/admin.env`
3. Put one line in the environment file: `ADMIN_TOKEN=<admin token>`. Use a
   token with 16 bytes or more.
4. Make an empty header file with mode `0600`:
   `sudo install -m 0600 /dev/null /etc/musicindex-live-relay/admin.header`
5. Put one line in the header file: `Authorization: Bearer <admin token>`.
6. Open a drop-in for the unit: `sudo systemctl edit musicindex-live-relay`
7. Add these two lines to the drop-in:

   ```ini
   [Service]
   EnvironmentFile=/etc/musicindex-live-relay/admin.env
   ```

8. Restart the relay: `sudo systemctl restart musicindex-live-relay`
9. Read the startup line: `journalctl -u musicindex-live-relay -n 20`
10. Make sure that the log has `restored reserved live items` with the state
    file path and a count.
11. Read the mode of the state file:
    `stat -c '%a %U %n' /var/lib/musicindex-live-relay/reserved-items.sqlite3`.
    Make sure that the mode is `600` (ADR 0009). The log line
    `corrected the mode of the state file` means that the relay found and
    fixed a wider mode at this start.

## Reserve An Item And Store The Broadcaster Token

The relay returns the broadcaster token one time only. If you lose the token
before you store it, the item is not usable. Delete it and reserve a new item.

1. Set a file mask that keeps new files private: `umask 077`
2. Reserve the item, and write the response to a private file:

   ```sh
   sudo curl -sS -X POST \
     -H @/etc/musicindex-live-relay/admin.header \
     -H 'Content-Type: application/json' \
     -d '{"label":"weekly show"}' \
     http://127.0.0.1:8018/v1/liveitems/reserved > reserve.json
   ```

3. Make sure that `reserve.json` holds `event_id` and `broadcaster_token`. A
   `409` means that another reserved item has the label.
4. Write the token to the token file of the publisher target:

   ```sh
   jq -r .broadcaster_token reserve.json \
     > ~/.config/musicindex-live-publisher/mixxx/tokens/default.token
   ```

5. Make sure that the token file has mode `0600` and its directory has mode
   `0700`.
6. Write the `event_id` from `reserve.json` into the publisher target.
7. Put the event URI into the `podcast:liveValue` block of the RSS feed. See
   `README.md`, section "RSS `podcast:liveValue`".
8. Delete `reserve.json`: `shred -u reserve.json`

## The Docker Compose Form

Use this section when the relay runs as a service of a Docker Compose stack.
The stophammer stack is the example. The commands use these values. Change
them for your host.

- The SSH name of the relay host is `relay-host`.
- The folder of the stack on the relay host is `/srv/stophammer`.
- The service is `live-relay`.
- The environment file of the service is
  `packaging/env/live-relay.compose.env`. It holds the line
  `ADMIN_TOKEN=<admin token>` with no quotation marks, and it has the mode
  `0600`.

No admin header file is necessary. Each command makes the header from the
environment file and sends it to `curl` through a pipe. The admin token is
not in a command argument.

### Make Sure That The Container Has A Volume

A container keeps the state file only on a volume. Without a volume at
`/var/lib/musicindex-live-relay`, a container recreate kills each reserved
item.

Do not print the output of `docker compose config`. It holds the admin token.

Run these commands on the relay host, in the folder of the stack.

1. Count the volume in the configuration of the stack:

   ```sh
   docker compose config live-relay | grep -c 'target: /var/lib/musicindex-live-relay$'
   ```

2. Make sure that the output is `1`. A `0` means that the stack gives the
   service no volume. Add a named volume in `docker-compose.override.yml`
   before you reserve an item.
3. Read the mounts of the container that runs:

   ```sh
   docker inspect "$(docker compose ps -q live-relay)" --format '{{range .Mounts}}{{.Type}} {{.Name}} {{.Destination}}{{println}}{{end}}'
   ```

4. Make sure that one line starts with `volume` and ends with
   `/var/lib/musicindex-live-relay`. No such line means that the container
   started before the volume was in the configuration. Recreate the service
   when no show is on air.
5. Read the startup line:

   ```sh
   docker compose logs --no-log-prefix live-relay 2>&1 | grep 'restored reserved live items'
   ```

6. Make sure that the line has the state file path and a count.

### The Operator Command

`tools/relay-event` reserves, lists and deletes the reserved items with one
command. Run it on the operator computer, not on the relay host. It needs
`bash`, `jq` and `ssh` on the operator computer, and `curl` on the relay
host.

The command sends one `curl` command to the relay host through SSH. The
admin token stays on the relay host. The broadcaster token goes through SSH
into the token file only. The command prints no token.

The command reads these environment variables:

| Variable | Default | Value |
|---|---|---|
| `RELAY_SSH_HOST` | none | The SSH name of the relay host. It is necessary. |
| `RELAY_STACK_DIR` | none | The folder on the relay host that holds the compose file of the relay stack. It is necessary. |
| `RELAY_ENV_FILE` | `packaging/env/live-relay.compose.env` | The environment file of the service. |
| `RELAY_URL` | `http://127.0.0.1:8018` | The address of the relay, as the relay host sees it. |

The command stops before SSH when one of the two necessary variables is not
set. To find the folder of the stack, run `docker compose ls` on the relay
host. The column `CONFIG FILES` shows the path of the compose file.

Set the variables one time in the shell configuration, for example in
`~/.zshenv`. Use the values of your host:

```sh
export RELAY_SSH_HOST=relay-host
export RELAY_STACK_DIR=/srv/stophammer
```

Run each command below in the folder of this repository.

To reserve an item:

1. Reserve the item with a show name and a path for the token file:

   ```sh
   tools/relay-event reserve "weekly show" "$HOME/relay-tokens/weekly-show.token"
   ```

2. Make sure that the last output line is the event identifier. The show
   name is the label of the item.
3. Give the token file and the event identifier to the broadcaster through a
   private channel. The token file is the only copy of the token.
4. Continue with steps 6 and 7 of "Reserve An Item And Store The Broadcaster
   Token".

The command makes the token file with the mode `0600`. It makes the folder
with the mode `0700` when the folder does not exist. It stops before the
reserve in these two conditions:

- The token file exists. The command never writes over a token file, so the
  token of a different item stays safe.
- The folder exists and its mode is not `0700`.

To list the reserved items:

```sh
tools/relay-event list
```

To delete a reserved item:

1. Read "Delete A Reserved Item And Tell Listeners". A delete is permanent.
2. Delete the item with its event identifier:

   ```sh
   tools/relay-event delete EVENT_ID
   ```

3. Read the label that the command shows. Type `yes` only when the label is
   that of the item to delete. Each other answer keeps the item.
4. Continue with steps 6 to 8 of "Delete A Reserved Item And Tell Listeners".

For a test against a relay on the operator computer, set
`RELAY_SSH_HOST=local`. The command then runs `curl` on that computer and
uses no SSH.

The steps below do the same work by hand.

### Reserve An Item From The Broadcaster Computer

Run these commands on the computer that has the publisher, not on the relay
host. The response goes through SSH into a private file on that computer, so
the broadcaster token is not in a file on the relay host.

1. Set a file mask that keeps new files private: `umask 077`
2. Reserve the item:

   ```sh
   ssh relay-host 'cd /srv/stophammer && sed -n "s/^ADMIN_TOKEN=/Authorization: Bearer /p" packaging/env/live-relay.compose.env | curl -sS -X POST -H @- -H "Content-Type: application/json" -d "{\"label\":\"weekly show\"}" http://127.0.0.1:8018/v1/liveitems/reserved' > "$HOME/reserve.json"
   ```

3. Make sure that the response has the two keys. This command does not print
   the token:

   ```sh
   jq 'has("event_id") and has("broadcaster_token")' "$HOME/reserve.json"
   ```

4. Make sure that the output is `true`. If it is not, read the error code:
   `jq .error "$HOME/reserve.json"`. The error code `label_already_reserved` means that another
   reserved item has the label.
5. Write the token to the token file of the publisher target:

   ```sh
   jq -r .broadcaster_token "$HOME/reserve.json" > "$HOME/.config/musicindex-live-publisher/mixxx/tokens/default.token"
   ```

6. Read the event identifier: `jq -r .event_id "$HOME/reserve.json"`
7. Delete the response file: `shred -u "$HOME/reserve.json"`
8. Continue with steps 5 to 7 of "Reserve An Item And Store The Broadcaster
   Token".

### The Other Procedures

- For a list or a delete, use the same pipe on the relay host:

  ```sh
  sed -n 's/^ADMIN_TOKEN=/Authorization: Bearer /p' packaging/env/live-relay.compose.env | curl -sS -H @- http://127.0.0.1:8018/v1/liveitems/reserved
  ```

- For a stop, a start or a restart, use `docker compose stop live-relay`,
  `docker compose start live-relay` or `docker compose restart live-relay`.
- For the log, use `docker compose logs --tail 20 live-relay`.
- The state file is in the volume. Copy it with
  `docker compose cp live-relay:/var/lib/musicindex-live-relay/reserved-items.sqlite3 FILE`
  while the service is stopped.

## Give A Grant To A Guest Broadcaster

A grant is a second token for one reserved item (ADR 0017). A guest
broadcaster publishes with the grant token. The primary token stays with
you. Only the primary token can issue, list or revoke a grant. A relay
without `ADMIN_TOKEN` has no reserved items, so it has no grants.

At the end of a grant, the relay replaces a block of that grant with the
end block of the grant. The relay does not examine the end block. Use an
end block that pays nobody. The publisher sends its dead block (publisher
ADR 0033) when it issues a grant. The commands below use `{}`, which pays
nobody.

Run these commands on the computer that has the publisher and the primary
token. The token goes to `curl` through SSH and a pipe, not as a command
argument. The commands use the token file of the publisher target `mixxx`.

1. Set a file mask that keeps new files private: `umask 077`
2. Put the event identifier in a shell variable. Type `read -r event_id`,
   push Enter, paste the identifier and push Enter again.
3. Issue a grant for four hours, with the label `guest DJ`:

   ```sh
   sed 's/^/Authorization: Bearer /' "$HOME/.config/musicindex-live-publisher/mixxx/tokens/default.token" | ssh relay-host "curl -sS -X POST -H @- -H 'Content-Type: application/json' -d '{\"label\":\"guest DJ\",\"expires_in_secs\":14400,\"end_block\":{}}' http://127.0.0.1:8018/v1/liveitems/$event_id/grants" > "$HOME/grant.json"
   ```

4. Make sure that the response has the two keys. This command does not
   print the token:

   ```sh
   jq 'has("grant_id") and has("token")' "$HOME/grant.json"
   ```

5. Make sure that the output is `true`. If it is not, read the error code:
   `jq .error "$HOME/grant.json"`. The error code `grant_limit_reached`
   means that the item has `MAX_GRANTS_PER_EVENT` live grants. The error
   code `event_not_reserved` means that the item is ephemeral.
6. Read the grant identifier and the end time:
   `jq '{grant_id, expires_at}' "$HOME/grant.json"`. Keep the grant
   identifier for a revoke.
7. Give the token to the guest on a private channel:
   `jq -r .token "$HOME/grant.json"`. The guest writes it to the token file
   of their publisher target. The relay shows the token one time only.
8. Delete the response file: `shred -u "$HOME/grant.json"`

To see the live grants of the item, run this command. The list gives no
token:

```sh
sed 's/^/Authorization: Bearer /' "$HOME/.config/musicindex-live-publisher/mixxx/tokens/default.token" | ssh relay-host "curl -sS -H @- http://127.0.0.1:8018/v1/liveitems/$event_id/grants" | jq .
```

To stop a grant before its end time, revoke it. Put the grant identifier in
a shell variable first: type `read -r grant_id`, push Enter, paste the
identifier and push Enter again. Then run this command:

```sh
sed 's/^/Authorization: Bearer /' "$HOME/.config/musicindex-live-publisher/mixxx/tokens/default.token" | ssh relay-host "curl -sS -X DELETE -H @- http://127.0.0.1:8018/v1/liveitems/$event_id/grants/$grant_id" | jq .
```

The response has `"revoked": true`. When the guest sent the last block,
`end_block_served` is `true`, and listeners get the end block. The guest
token then gets `403 invalid_token`. The error code `grant_not_found`
means that the grant ended before the revoke.

After the end of a grant, a keepalive gets `409 lease_expired` while the end
block is on air. Publish with the primary token to go back on air.

Make a backup of the state file after each issue and each revoke. See "Back
Up The State File".

## Back Up The State File

The state file holds the identifier, the label, the creation time and the
token hash of each reserved item. ADR 0017 R-GRANT-6 adds grants and their
end blocks. The file holds no token.

**A lost state file kills every reserved item at the next restart.** Each
stored broadcaster token becomes invalid. Each RSS feed that names a reserved
item points to an event that does not exist. You must reserve each item
again, give each publisher a new token, and change each feed.

The relay also writes the file for grant changes and grant sender changes.
Make a backup after each reserve, delete, grant issue and grant revoke.

ADR 0017 R-GRANT-6 migrates schema version 1 to version 2 at startup.
Before the first start of that build, back up the version 1 state file.
A rollback to a build that reads only version 1 needs that earlier backup.

The state file has the mode `0600` (ADR 0009). Only the relay user or root
can read it. Use the relay user or `sudo` for each command below, as shown.

1. Stop the relay: `sudo systemctl stop musicindex-live-relay`
2. Copy the file and keep its mode:

   ```sh
   sudo cp -p /var/lib/musicindex-live-relay/reserved-items.sqlite3 \
     /root/reserved-items-$(date -u +%Y%m%dT%H%M%SZ).sqlite3
   ```

3. Start the relay: `sudo systemctl start musicindex-live-relay`
4. Keep the backup with mode `0600`. It holds token hashes.

A backup is a copy at one time. Know these two results before you restore one:

- An item that you reserved after the backup is not in it. That item dies.
- An item that you deleted after the backup is in it. That item comes back,
  and its old broadcaster token is valid again. Delete it again after the
  restore.

## Rotate The Admin Token

The relay keeps the admin token in memory only. A rotation does not change the
state file, and each broadcaster token stays valid.

A rotation restarts the relay. Each ephemeral item dies. A reserved item can
serve a grant end block at startup (ADR 0017 R-GRANT-6). Rotate when no
show is on air.

1. Make a new token with 16 bytes or more: `openssl rand -base64 32`
2. Put the new token in `/etc/musicindex-live-relay/admin.env`.
3. Put the new token in `/etc/musicindex-live-relay/admin.header`.
4. Restart the relay: `sudo systemctl restart musicindex-live-relay`
5. List the reserved items with the new token:

   ```sh
   sudo curl -sS -H @/etc/musicindex-live-relay/admin.header \
     http://127.0.0.1:8018/v1/liveitems/reserved
   ```

6. Make sure that the list answers `200`. A `403` means that the two files
   hold different tokens.
7. Give the new token to each tool that uses the admin routes.

## What A Restart Looks Like

A restart keeps each reserved item, its broadcaster token and its grants
(ADR 0017 R-GRANT-6). The relay does not restore the earlier snapshot. A
restored snapshot can send listener payments to a track that stopped hours
before. If a grant sent the last block, the relay serves its end block at
startup. The end block starts at `seq` 1 and stays for one lease period. A
keepalive does not renew it and gets `409 lease_expired`. Only a publish
replaces it. The relay serves the end block even if the grant expired while
the relay was stopped.

When no grant sent the last block, the restored item has no snapshot until
the next publish:

- `GET /v1/liveitems/{event_id}/remoteValue` gives `200` with `{}`.
- Socket.IO sends `{}` at connect.
- `GET /v1/liveitems/{event_id}/metadata` gives `404 metadata_not_found`.
  Only `event_not_found` means that the item does not exist.
- A keepalive gives `409 lease_expired`. The broadcaster must publish.
- The sequence number starts again at zero.

The earlier replay buffer does not survive. An SSE client with an old
`Last-Event-ID` can get no replay. The list shows no `last_publish_at`
until the next publish.

The first publish brings the item back on air with the same identifier.

## Delete A Reserved Item And Tell Listeners

**A delete is permanent.** The relay removes the row from the state file. A
restart does not bring the item back, and its broadcaster token becomes
invalid.

1. List the reserved items:

   ```sh
   sudo curl -sS -H @/etc/musicindex-live-relay/admin.header \
     http://127.0.0.1:8018/v1/liveitems/reserved
   ```

2. Find the `event_id` of the item. Use its `label`.
3. Stop the publisher target that uses the item.
4. Delete the item:

   ```sh
   sudo curl -sS -X DELETE -w '%{http_code}\n' \
     -H @/etc/musicindex-live-relay/admin.header \
     http://127.0.0.1:8018/v1/liveitems/reserved/<event_id>
   ```

5. Make sure that the answer is `204`. A `404 event_not_found` means that no
   reserved item has the identifier.
6. In each RSS feed, remove the `podcast:liveValue` block of the item. As an
   alternative, put the URI of a new item in the block.
7. Remove the token file of the item from the publisher configuration.
8. Make a backup of the state file. See "Back Up The State File".

The relay tells the connected listener apps. Each SSE stream ends. Each
Socket.IO client gets `{}` and is disconnected. Each route of the identifier
then answers `404 event_not_found`. A listener app that reads the RSS feed
again finds the change.

## Recover From A Corrupt State File

The relay does not start with a corrupt or unreadable state file. It does not
change, delete or make again the file. Five failed starts in 300 seconds stop
the restart loop, and systemd marks the unit `failed`.

1. Read the unit state: `systemctl status musicindex-live-relay`
2. Read the error: `journalctl -u musicindex-live-relay -n 20`
3. Find the line `relay stopped with an error`. It names the state file and
   the cause.
4. If the cause is a schema version, do not change the file. Install the relay
   build that wrote the file, and stop here.
5. Copy the damaged file to a safe place. Keep it for analysis:

   ```sh
   sudo cp -p /var/lib/musicindex-live-relay/reserved-items.sqlite3 \
     /root/reserved-items-corrupt-$(date -u +%Y%m%dT%H%M%SZ).sqlite3
   ```

6. If you have a backup, copy it into place:

   ```sh
   sudo install -m 0600 -o musicindex-live-relay -g musicindex-live-relay \
     /root/reserved-items-<time>.sqlite3 \
     /var/lib/musicindex-live-relay/reserved-items.sqlite3
   ```

   The owner is the service user, so that the relay can open the file.

7. If you have no backup, remove the damaged file. The relay makes a new empty
   file at the next start:
   `sudo rm /var/lib/musicindex-live-relay/reserved-items.sqlite3`
8. Clear the failed state: `sudo systemctl reset-failed musicindex-live-relay`
9. Start the relay: `sudo systemctl start musicindex-live-relay`
10. Read the startup line, and make sure that the restored count is correct.
11. If you used a backup, delete each item that you deleted after the backup.
12. If you had no backup, reserve each item again. Give each publisher its new
    token, and change each RSS feed.
