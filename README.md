# Codename Home

Run your own messaging node in one container. One home supports an owner and up to 31 other people, each with their own identity, passkey, contacts and message archive. Phones and homes connect over Iroh. No VPN account, inbound internet port or separate relay container is required.

Use Codename 1.0.4 or later on iPhone. The invitation page links to TestFlight. External installs depend on Apple’s beta review. After installing, tap the original invitation again.

## Start with Docker Compose

Save [compose.yaml](https://raw.githubusercontent.com/friendlyventures/codename-home/main/compose.yaml) in its own directory. From that directory run

```sh
docker compose up -d
```

Or run the [public image](https://github.com/orgs/friendlyventures/packages/container/package/codename-home) directly on Linux AMD64 or ARM64 with a persistent volume.

```sh
docker run -d --name codename-home --restart unless-stopped \
  -p 127.0.0.1:8782:8782 -v codename-home-data:/data \
  ghcr.io/friendlyventures/codename-home:latest
```

Choose one method. Each example uses its own volume. The node creates its identity automatically on an empty volume. Pin `0.9.0` in place of `latest` to stay on this release.

## Join a home

1. Open [the setup page](http://127.0.0.1:8782/) on the Docker host. For a remote host, forward the port with `ssh -N -L 8782:127.0.0.1:8782 user@server` and open the page on your laptop.
2. In Codename on your iPhone, tap **Scan QR code**. Choose **Create account**, enter your name and any required registration password, then save your own passkey.
3. Let others scan the same QR, or choose **Copy QR image** or **Copy private link** to send it privately. Each new member becomes a contact of the owner. Other members keep separate contacts and chats.

The owner can also use **Profile → Invite someone** to share a one-use link that expires after 24 hours. **Cancel invitation** invalidates that link. To connect to an existing account on another node, use **Share contact** in Chats.

## Registration settings

Registration is open by default. Keep the setup port private. Anyone with the household QR or its link can register while registration is open unless you set a password. The first person to finish registration becomes the owner. Claim your own account before sharing the QR.

| Docker environment variable | Effect |
| --- | --- |
| `CODENAME_ALLOW_REGISTRATION` | Set to `false` for recovery only. This blocks new accounts even from previously issued links. Default is `true`. |
| `CODENAME_REGISTRATION_PASSWORD` | Optional nonempty password for new accounts, including one-use invitations. Share it separately. Leave the variable unset to skip it. |

With the public Compose file, set these variables in a private `.env` beside `compose.yaml`, then run `docker compose up -d`. Docker administrators can inspect environment variables. Existing accounts keep working when settings change. The household link survives restarts and works again if you reopen registration. If it leaks, close registration or set a new password before reopening.

## Recover an account

Scan the regular home QR, then choose **Recover with passkey**. An invitation also offers **I already have an account**. Select the passkey you saved for that home. A replacement phone gets a new device credential and syncs the existing chats. Other signed-in devices stay connected. A display name or another invitation cannot recover an account. There is no reset for a lost passkey.

To revoke a lost phone, list the account and device IDs and revoke the matching device. Omit `--person ACCOUNT_ID` for the owner.

```sh
docker compose exec home codename-home people --data /data
docker compose exec home codename-home devices --data /data --person ACCOUNT_ID
docker compose exec home codename-home revoke --data /data --person ACCOUNT_ID --id DEVICE_ID
```

## Update

```sh
docker compose pull
docker compose up -d
```

Keep the same Compose project and volume. The identity, passkey registrations and messages live in `/data`. With Docker Run, pull the image and recreate the container using the same named volume. Home 0.9.0 keeps existing 0.8.0 archives. Installations from 0.7 or earlier require a fresh volume.

## Trust and privacy

Use test conversations. Contacts can see your profile photo, typing activity and delivery and read receipts. The operator of a home can read that home's archives. There is no device-to-device end-to-end encryption. Protect the data volume. A passkey authenticates a person to their node and cannot restore a deleted archive. The default Iroh relay can observe endpoint IDs and traffic patterns. The Codename domain provides iPhone link handling, passkey association and the install page. Invitations carry their private code in the URL fragment. The home verifies passkeys and stores account data.
