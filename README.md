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

No build has been published here yet. Each build will be listed on the [Releases page](https://github.com/liberators-ai/swift-letter-releases/releases), with the newest one marked **Latest**.

Each release has two files:

- `Swift Letter <version>.dmg`, a disk image to install from.
- `SwiftLetter-<version>.zip`, the archive that the app's update check downloads. It holds the same app.

You need a Mac with Apple silicon (M1 or later) and macOS 15 or later.

## Install

1. Download the `.dmg` file from the newest release.
2. Open it.
3. Drag **Swift Letter** onto **Applications**.
4. Open Swift Letter from your Applications folder.

To add a mail account, click **Add Account…** in the window and follow the steps.

## Check a download

Every build is signed with the Developer ID of AI LABS PC, team `V2897X8NBL`, and notarized by Apple. To check a file yourself, run these commands in Terminal.

1. Compare the file's SHA-256 with the `sha256:` line in the release notes:

	```sh
	shasum -a 256 SwiftLetter-<version>.zip
	```

2. After you install the app, check who signed it. The output must include `TeamIdentifier=V2897X8NBL`:

	```sh
	codesign -dv "/Applications/Swift Letter.app" 2>&1 | grep TeamIdentifier
	```

3. Check that Gatekeeper accepts it. The output must say `accepted` and `source=Notarized Developer ID`:

	```sh
	spctl -a -t exec -vv "/Applications/Swift Letter.app"
	```

## How Swift Letter finds updates

The update check reads this repository's release list from `api.github.com`. It sends no account, no token and nothing about your mail. GitHub sees the request and the address it comes from, as it does for any web page.

To update, Swift Letter downloads the newer version's `SwiftLetter-<version>.zip` and checks two things first:

- The file's SHA-256 matches the `sha256:` line in the release notes.
- The app inside is signed by team `V2897X8NBL` and meets the same code requirement as the copy you run.

If either check fails, Swift Letter deletes the file and installs nothing.

The switch for the update check is in Settings, **General**, **Updates**.

## Release format

The update check reads a release only when all of these hold:

- The release is published, not a draft and not a pre-release.
- The tag is a version number such as `v0.3.11`. A tag with a suffix, such as `v0.3.11-beta`, is ignored.
- The version is higher than the version of the app that asks. Builds with the same version number count as the same version.
- The release has an asset named `SwiftLetter-<version>.zip`, which holds exactly one `.app` at its top level.
- The release notes have a line `sha256: <64 hex digits>` for that zip.

## Licence

Swift Letter is released under the MIT License. See [LICENSE](LICENSE). Each release lists the third-party code it is built with, and the licences of that code, in a `THIRD_PARTY_NOTICES` file attached to the release.
