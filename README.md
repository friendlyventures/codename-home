# Codename Home

Run your own one-person archive for the Codename iPhone beta. This repository distributes Docker images and a small management script. You control the machine, the archive and when to install updates.

## First run

Use a Mac or Linux machine with Docker running Linux containers (amd64 or arm64), current Docker Compose v2 or later, Git, curl and either sha256sum or shasum. Keep the machine awake and connected. The home only needs outbound internet access. No VPN, domain, port forwarding or registry account is needed.

```sh
git clone https://github.com/friendlyventures/codename-home.git
cd codename-home
./home init "Your name"
```

Run `init` once. Open the private setup link it prints on the same computer. On a Mac it opens in Chrome automatically when possible. Install Codename from your TestFlight invitation. In build 23 or later tap **Scan QR code**, point the phone at the page, check the home ID and tap **Pair this iPhone**. The iPhone Camera app also works. Your phone only needs internet access.

The page shows a QR code for up to 15 minutes. Anyone with the link or QR can pair one device with your **entire archive**. Keep the terminal output private. Use **Cancel code** to invalidate an unused code immediately or `./home web` to get a fresh link. Closing the page alone leaves the code valid until expiry.

If Docker runs on a remote server, use `./home pair` in your SSH session to scan directly from the terminal. For the web interface, forward the loopback port with `ssh -L 8782:127.0.0.1:8782 USER@SERVER`, run `./home web` in that session and open the printed link on your computer. Keep port 8782 bound to loopback.

## Add a contact

With Codename 1.0.1 and Home 0.3.0 or later, both of you can do this on your phones.

1. In Chats, tap **Share contact**. Send the invitation to one person in Messages or email. Anyone with the link can ask to connect. The first request claims it, and it expires in 24 hours.
2. Your contact taps the link in Messages or email. In build 23 it opens directly in Codename. If they see the website, they can tap **Open in Codename** or install the beta and return to the original link. They check your name and public ID and tap **Send request**. They can also paste the link under **Add contact**.
3. Open Chats and check the request. Confirm the public IDs over a channel you trust before tapping **Approve**. Names are self-chosen. **Decline** dismisses the request and consumes the invitation.

Both homes need to be online together to finish the exchange. If a request expires or is declined, share a new link. The iPhone camera QR is for your own devices only. Do not send it to a contact.

### Manual setup for older clients

Use **Copy ID** on the setup page, **Share home ID** in your iPhone profile, or `./home id`. Send only that **public home ID** to your contact. Check each other's full IDs over a channel you already trust. Each operator must add the other ID. The name is a local label.

```sh
./home add "Contact name" THEIR_PUBLIC_HOME_ID
```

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

Use non-sensitive messages during the pilot. Both homes can read and store conversations. Iroh authenticates connections by public key. The beta uses [Iroh’s public relay](https://www.iroh.computer/services/hosting) in US East, which can observe endpoint IDs, timing and traffic volume and may be rate limited or unavailable. The iPhone and each home need access to the same relay. Only the setup page is published to the Docker host, at `127.0.0.1:8782`. Device-to-device end-to-end encryption is outside this beta.
