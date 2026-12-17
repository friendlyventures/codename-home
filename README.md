# Codename Home

Run a home for yourself, family or friends in one Docker container. Each person has their own public identity, contacts, devices and message archive. This repository distributes Docker images and a small management script for the Codename iPhone beta.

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

## Share your server with another person

Home 0.7.0 and the latest iPhone app let you invite people directly from your phone. You can host up to 32 people including the owner and pending accounts. The person who originally paired with this home is the owner. Anyone administering the server can read the archives and issue device credentials. Share a server only with people who trust its operator.

1. On the owner's iPhone, open **Profile → Add person** and enter the new person's display name.
2. Tap **Share invitation** and choose Messages. Send the link privately to one person. Anyone with the link can claim that account.
3. The recipient opens the link on an unpaired iPhone, checks the name and taps **Join home**. If they need to install Codename first, they need separate TestFlight access. Have them install the latest build and tap the original link again.
4. Use **Share contact** to start chatting. People on the same server choose their own contacts.

Each invitation works once for 24 hours. You can share it again or cancel it while the invitation sheet is open. If you close the sheet, the link remains active. To replace it, enter the same name again before the other person joins. Once they have joined, this flow cannot add another device to their account.

### Optional QR setup

1. On the owner's iPhone, open **Profile → Add person → Use the web setup page instead**. Keep the eight-digit code private. It works once for five minutes.
2. On the computer running Docker, open [the setup page](http://127.0.0.1:8782/) without a pairing link and choose **Add person**. Enter the new person's name and your approval code. Choose a distinct name on this server.
3. Have the new person tap **Scan QR code** in Codename on their iPhone, scan **their** new QR and tap **Pair this iPhone**. If they're elsewhere, choose **Copy private pairing link** and send it directly to them. They can paste it under **Enter manually**.
4. Use **Share contact** to start chatting. Sharing a server doesn't add anyone to your contacts.

The QR and link grant access to that person's account for one pairing and expire after 15 minutes. If they expire before pairing, repeat with the same name and a new approval code. Once someone has paired, this process cannot give another device access to their account. Use `./home people` to list member IDs. **`./home web` pairs a device with the owner's archive.** Keep that code to yourself.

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
- `./home devices` lists owner devices. `./home revoke DEVICE_UUID` blocks future access by a device. This cannot remove existing copies.
- To manage another person's devices, use their member ID from `./home people`. Run `./home devices MEMBER_ID`, `./home pair MEMBER_ID` for a replacement phone, or `./home revoke DEVICE_UUID MEMBER_ID`. Check the member ID before showing a pairing code.
- All home keys, device grants and message history live in the Docker volume `codename-home_archive`. Use encrypted storage. Stop the home before backing up the entire volume. Never use `docker compose down -v`, delete that volume, or run a second copy of your identity.
- A healthy container confirms the local API responds. To verify delivery, exchange a message and a reply with an approved contact.

## Privacy and availability

Use non-sensitive messages during the pilot. Both homes can read and store conversations. Iroh authenticates connections by public key. The beta uses [Iroh’s public relay](https://www.iroh.computer/services/hosting) in US East, which can observe endpoint IDs, timing and traffic volume and may be rate limited or unavailable. The iPhone and each home need access to the same relay. Only the setup page is published to the Docker host, at `127.0.0.1:8782`. Device-to-device end-to-end encryption is outside this beta.
