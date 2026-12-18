# Codename Node

Run your own messaging node in one container. A node supports an owner and up to 31 other people, each with their own identity, passkey, contacts and message archive. Phones and nodes connect over Iroh. No VPN account, inbound internet port or separate relay container is required.

Use Codename 1.0.6 or later on iPhone. The invitation page links to TestFlight. External installs depend on Apple’s beta review. After installing, tap the original invitation again.

## Start with Docker Compose

Upgrade from 0.10.x or 0.11.x in place. Older pilots require a fresh volume.

Save [compose.yaml](https://raw.githubusercontent.com/friendlyventures/codename-node/main/compose.yaml) in its own directory. From that directory run

```sh
docker compose up -d
```

Or run the [public image](https://github.com/orgs/friendlyventures/packages/container/package/codename-node) directly on Linux AMD64 or ARM64 with a persistent volume.

```sh
docker run -d --name codename-node --restart unless-stopped \
  -p 127.0.0.1:8782:8782 -v codename-node-data:/data \
  ghcr.io/friendlyventures/codename-node:latest
```

Choose one method. Each example uses its own volume. The node creates its identity automatically on an empty volume. Pin `0.12.1` in place of `latest` to stay on this release.

## Join a node

1. Open [the setup page](http://127.0.0.1:8782/) on the Docker host. For a remote host, forward the port with `ssh -N -L 8782:127.0.0.1:8782 user@server` and open the page on your laptop.
2. In Codename on your iPhone, tap **Scan QR code**. Choose **Create account**, enter your name and any required registration password, then save your own passkey.
3. Let others scan the same QR, or choose **Copy QR image** or **Copy private link** to send it privately. Each new member becomes a contact of the owner. Other members keep separate contacts and chats.

The owner can also use **Profile → Invite someone** to share a one-use link that expires after 24 hours. **Cancel invitation** invalidates that link. To connect with an existing account, use **Share contact** in Chats. Verify the other person’s **Account ID** before approving a contact request. The **Node ID** on the setup screen identifies the server.

## Registration settings

**Keep the setup port private.** Registration is open by default. Anyone with the shared QR code or its link can register unless you set a password. The first person to register becomes the node owner. Create your account before sharing the code.

| Docker environment variable | Effect |
| --- | --- |
| `CODENAME_ALLOW_REGISTRATION` | Set to `false` for recovery only. This blocks new accounts even from previously issued links. Default is `true`. |
| `CODENAME_REGISTRATION_PASSWORD` | Optional nonempty password for new accounts, including one-use invitations. Share it separately. Leave the variable unset to skip it. |

With the public Compose file, set these variables in a private `.env` beside `compose.yaml`, then run `docker compose up -d`. Docker administrators can inspect environment variables. Existing accounts keep working when settings change. The shared registration link survives restarts and works again if you reopen registration. If it leaks, close registration or set a new password before reopening.

## Recover an account

Scan the node’s QR code. Choose **I already have an account** or, if registration is closed, **Recover with passkey**. Select the passkey you saved for that node. A replacement phone gets a new device credential and syncs the existing chats. Other signed-in devices stay connected. A display name or another invitation cannot recover an account. There is no reset for a lost passkey.

To revoke a lost phone, list the account and device IDs and revoke the matching device. Omit `--person ACCOUNT_ID` for the owner.

```sh
docker compose exec node codename-node people --data /data
docker compose exec node codename-node devices --data /data --person ACCOUNT_ID
docker compose exec node codename-node revoke --data /data --person ACCOUNT_ID --id DEVICE_ID
```

## Log out or delete an account

**Profile → Log out** revokes the current device and removes its local messages and drafts. Sign back in with the node QR and your passkey. If the node is unreachable, **Clear this phone only** removes the local copy and leaves the server session unconfirmed. An operator can revoke that device.

**Profile → Delete account** requires an online device, typing `DELETE` and verifying the account’s passkey. The node erases that person’s archive, profile, invites and credentials, then rejects all their devices. Remove the obsolete passkey from your password manager separately. This cannot erase offline copies, backups or other people’s messages. A phone clears its local archive when it learns its session was revoked.

Contacts on updated nodes see **Deleted account** and keep a read-only chat. The node retries authenticated notifications to known contacts and pending requests for up to seven days. Until acknowledged or expired, it retains the endpoint key and remaining destination IDs. A retired member endpoint stays available for at least ten minutes to reject stale sessions. A node offline for the whole period may miss the notice. A recipient keeps the retired ID to prevent reconnection.

Deleting the owner keeps the node ID, setup QR, registration settings and other accounts intact. The node no longer has an owner account. Use the node QR for new members. New registrations get fresh account IDs and no automatic contact with the former owner.

## Update

```sh
docker compose pull
docker compose up -d
```

Keep the same Compose project and volume. The identity, passkey registrations and messages live in `/data`. With Docker Run, pull the image and recreate the container using the same named volume.

## Message status

**Sent** means the recipient’s node stored the message. **Delivered** means one of their devices acknowledged it. **Read** means the message appeared in their active chat.

## Optional iPhone notifications

Messaging works without a push service. During the pilot, participating node operators receive an individual enrollment key. If you have one, set `CODENAME_PUSH_KEY` in your private Compose `.env` file and run `docker compose up -d`. Keep the key out of the repository. Leave it unset to disable enrollment and sending on the node.

On TestFlight build 50 or later, connect to the enrolled node and choose **Profile → Notifications**. Allow notifications and stay in the app while your device verifies delivery. Each phone opts in separately. A background alert says **New message**. Apple and the gateway see device and timing information. The notification carries no name or message text. Alerts may be grouped or missed, and a queued alert can still arrive after opt-out. Opening the app syncs with the node. An alert never marks a message delivered or read.

## Trust and privacy

Use test conversations. Contacts can see your profile photo, typing activity and delivery and read receipts. Node operators can read the archives on their nodes. There is no device-to-device end-to-end encryption. Protect the data volume. A passkey authenticates a person to their node and cannot restore a deleted archive. The default Iroh relay can observe endpoint IDs and traffic patterns. The Codename domain provides iPhone link handling, passkey association and the install page. Invitations carry their private code in the URL fragment. The node verifies passkeys and stores account data.
