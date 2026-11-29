<p align="center">
<img src="assets/AppIcon.svg" width="128" height="128" alt="Swift Letter app icon">
</p>

<h1 align="center">Swift Letter</h1>

<p align="center">A native IMAP mail client for macOS, built by Liberators AI.</p>

This repository holds the signed and notarized Mac builds of Swift Letter, and nothing else. The source code is in a private repository.

| Light | Dark |
|---|---|
| <img src="assets/main-window-light.png" width="400" alt="The main window in light mode, with a message open"> | <img src="assets/main-window-dark.png" width="400" alt="The main window in dark mode, with a message open"> |

The mail in these pictures is made up, on two demo accounts.

Swift Letter keeps an offline copy of your mail on your Mac, searches it without regard to case or Greek accents, and opens messages with JavaScript off and remote content blocked until you ask for it. It sends mail only when you click **Send** or **Unsubscribe**. It never expunges a message: **Delete** moves it to Trash. AI features stay off until you turn AI on for an account.

Swift Letter is in development. Expect changes between releases.

## Download

Each build is listed on the [Releases page](https://github.com/liberators-ai/swift-letter-releases/releases). The newest one is marked **Latest**.

Each release has three files:

- `SwiftLetter-<version>.dmg`, a disk image to install from.
- `SwiftLetter-<version>.zip`, the archive that the app downloads when it updates itself. It holds the same app.
- `THIRD_PARTY_NOTICES`, the licences of the code Swift Letter is built with.

You need a Mac with Apple silicon (M1 or later) and macOS 15 or later.

## Install

1. Download the `.dmg` file from the newest release.
2. Open it.
3. Drag **Swift Letter** onto **Applications**.
4. Open Swift Letter from your Applications folder.

To add a mail account, click **Add Account…** in the window and follow the steps.

## Check a download

Every build is signed with the Developer ID of AI LABS PC, team `V2897X8NBL`, and notarized by Apple. To check a file yourself, run these commands in Terminal.

1. Compare the file's SHA-256 with the line for that file in the release notes:

	```sh
	shasum -a 256 SwiftLetter-<version>.dmg
	```

2. After you install the app, check who signed it. The output must include `TeamIdentifier=V2897X8NBL`:

	```sh
	codesign -dv "/Applications/Swift Letter.app" 2>&1 | grep TeamIdentifier
	```

3. Check that Gatekeeper accepts it. The output must say `accepted` and `source=Notarized Developer ID`:

	```sh
	spctl -a -t exec -vv "/Applications/Swift Letter.app"
	```

## How Swift Letter updates itself

Swift Letter updates itself with [Sparkle](https://sparkle-project.org). At launch and then every hour, it reads [`appcast.xml`](appcast.xml) in this repository, which lists each build with its version and the address of its zip. The request sends no account, no token and nothing about your mail. GitHub sees the request and the address it comes from, as it does for any web page.

When a newer build is listed, Swift Letter downloads its zip in the background. Before it installs anything, Sparkle checks two signatures:

- The zip's EdDSA signature in `appcast.xml` must match the public key built into the app. Only the holder of the private key, Liberators AI, can make that signature.
- The app inside the zip must have a valid Apple code signature. Every build here is signed by team `V2897X8NBL`.

If either check fails, nothing is installed. If both pass, the new version is installed when you quit Swift Letter, and it runs the next time you open the app. Swift Letter runs in the macOS App Sandbox, so the install is done by Sparkle's installer service, not by the app itself.

Two switches in Settings, **General**, **Updates** turn off the hourly check or the automatic install. **Check Now** checks at once, and so does **Check for Updates…** in the **Swift Letter** menu.

## Release format

Each release follows these rules:

- The tag is `v` and the version, such as `v0.3.11`. The version is `0.3.<build>`, and the build number grows by one with every release.
- The release has the assets `SwiftLetter-<version>.zip` and `SwiftLetter-<version>.dmg`. The zip holds exactly one `Swift Letter.app` at its top level. The app is signed by team `V2897X8NBL`, notarized and stapled.
- The release notes end with the SHA-256 of the disk image and a line `sha256: <64 hex digits> SwiftLetter-<version>.zip`.
- `appcast.xml` gets one new item for the build, with `sparkle:version` set to the build number and the zip's length and EdDSA signature. Sparkle compares that build number with the app's own.

## Licence

Swift Letter is released under the MIT License. See [LICENSE](LICENSE). Each release lists the third-party code it is built with, and the licences of that code, in a `THIRD_PARTY_NOTICES` file attached to the release.
