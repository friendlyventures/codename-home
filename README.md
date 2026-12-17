# Codename Home

Run your own one-person archive for the Codename iPhone beta. This repository distributes Docker images and a small management script. You control the machine, the archive and when to install updates.

## First run

Use a Mac or Linux machine with Docker running Linux containers (amd64 or arm64), current Docker Compose v2 or later, Git, curl and either sha256sum or shasum. Keep the machine awake and connected. The home only needs outbound internet access. No VPN, domain, port forwarding or registry account is needed.

```sh
git clone https://github.com/friendlyventures/codename-home.git
cd codename-home
./home init "Your name"
./home id
```

Run `init` once. Send your **public home ID** (64 hex characters) to your contact. Check each other's full IDs over a channel you already trust. Each operator must add the other ID. The name is a local label.

```sh
./home add "Contact name" THEIR_PUBLIC_HOME_ID
./home pair
```

Install the external Codename build from your TestFlight invitation. Scan the QR code with the iPhone camera, verify your own home ID, and tap **Pair this iPhone**. You can also paste the full `iroh://` link into the pairing screen. Each pairing link grants full access to your archive, works once and expires in 15 minutes. Never share a pairing link, QR code or archive with a contact. Run `./home pair` again if it expires.

Choose your contact under Chats. Messages can wait at your home until the other server reconnects. Open the app to sync. The beta has no background push alerts.

## Updates and operation

From the same checkout, run the following to download the latest image, verify its SHA-256 checksum and refresh the running container. The script checks that your home ID is unchanged.

```sh
git pull --ff-only
./home update
```

- `./home status` shows container health. `./home stop` and `./home start` pause and resume the home.
- `./home devices` lists paired devices. `./home revoke DEVICE_UUID` blocks future access by a device. This cannot remove existing copies.
- Your home key, device grants and message history live in the Docker volume `codename-home_archive`. Use encrypted storage. Stop the home before backing up the entire volume. Never use `docker compose down -v`, delete that volume, or run a second copy of your identity.
- A healthy container confirms the local API responds. To verify delivery, exchange a message and a reply with an approved contact.

## Privacy and availability

Use non-sensitive messages during the pilot. Both homes can read and store conversations. Iroh authenticates connections by public key. The beta uses [Iroh’s public relay](https://www.iroh.computer/services/hosting) in US East, which can observe endpoint IDs, timing and traffic volume and may be rate limited or unavailable. This build uses relay-only transport. It exposes no Docker ports. The iPhone and each home need access to the same relay. Device-to-device end-to-end encryption is outside this beta.
