# Codename Home

Run your own messaging node in one container. One home supports an owner and up to 31 other people, each with their own identity, passkey, contacts and message archive. Phones and homes connect over Iroh. No VPN account, inbound internet port or separate relay container is required.

This is a private iPhone beta. Install Codename 1.0.3 or later from your TestFlight invitation. A home invitation does not grant TestFlight access.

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

Choose one method. Each example uses its own volume. The node creates its identity automatically on an empty volume. Pin `0.8.0` in place of `latest` to stay on this release.

## Claim the home

1. Open [the setup page](http://127.0.0.1:8782/) on the Docker host. For a remote host, forward the port with `ssh -N -L 8782:127.0.0.1:8782 user@server` and open the page on your laptop.
2. In Codename on your iPhone, tap **Scan QR code**. Scan the private owner QR, select **Create account**, choose your display name and save a passkey. Your phone can use cellular.
3. Once you join, the page switches to a code for returning users. Keep access to the password manager that holds your passkey.

**Keep port 8782 private.** Anyone who can open the setup page before the first account is created can claim the node. The owner QR expires after 15 minutes. Reloading the page replaces it. If you map another host port, keep the container port at 8782.

## Invite someone

- In **Profile → Invite someone**, tap **Share invitation** and choose Messages. The recipient opens the link, chooses **Create account**, enters their name and saves their own passkey. You automatically become contacts. Other accounts on the node stay separate.
- To share an image, tap **Show web setup code** in the same menu. Enter the eight digits on the home page and select **Create invitation**. Let the recipient scan the QR, or use **Copy QR image** or **Copy private link**. Some browsers offer **Save QR image** instead.

Send each invitation privately. Anyone who has it can use it once within 24 hours. **Cancel invitation** invalidates an unused link. Closing the sharing screen leaves it usable. If someone already runs their own node, use **Share contact** in Chats to exchange a contact request instead.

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

Keep the same Compose project and volume. The identity, passkey registrations and messages live in `/data`. With Docker Run, pull the image and recreate the container using the same named volume. Home 0.8.0 starts a new passkey-only pilot and requires an empty volume for installations from 0.7 or earlier. Old device credentials do not transfer.

## Trust and privacy

Use test conversations. The operator of a home can read that home's archives. There is no device-to-device end-to-end encryption. Protect the data volume. A passkey authenticates a person to their node and cannot restore a deleted archive. The default Iroh relay can observe endpoint IDs and traffic patterns. The Codename domain provides iPhone link handling, passkey association and the install page. Invitations carry their private code in the URL fragment. The home verifies passkeys and stores account data.
