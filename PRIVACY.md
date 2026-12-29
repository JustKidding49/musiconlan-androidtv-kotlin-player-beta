# Music On LAN: Privacy policy

*Version of 2026-12-29, for Android TV.*

Music On LAN is an application for Android TV. It plays the music of **your own Music Assistant server** on your local network. This page says what the application keeps, what it sends and to whom.

**In short:** the application has no account, no advertising, no analytics and no tracking. The application itself sends nothing to its developer; only you can decide to e-mail a diagnostic report. Google Play may show the developer crash and performance data, as described below. Your data stays on your TV and goes only to the servers you choose.

## What stays on your TV

Stored in a private folder of the application, only readable by it:

- **Music Assistant server:** its address and ports, the user name used to sign in, and the **access token** that the server gives after sign-in. Your **password is not kept**: it is held in a private, encrypted file only while the sign-in request is running, then erased as soon as the server answers.
- **Player identity and pairing:** a key pair that identifies this TV as a player to the server, and the pairing key agreed with it.
- **Home Assistant (optional):** its address and a refresh key. Your Home Assistant password is used once to sign in and is never stored.
- **Home Assistant notifications (optional, off by default):** when turned on, the application reads the notifications addressed to it (identifier starting with `musiconlan_`, or the `musiconlan_notify` event) and shows them. They are held in memory only while waiting to be shown, never stored and never sent elsewhere.
- **Light scenes (optional):** the scenes you create (names, lights and colors).
- **Settings:** language, display style, screensaver, clock and date options, accessibility choices.
- **Technical information about the TV** (model, Android version, wired or Wi-Fi connection) shown in the help and in the diagnostic report. It stays on the TV. Your Music Assistant server only receives what any player announces: the player name (with the TV name), the manufacturer of the device, the product name "Android TV" and the application version.

**To erase it:** *Settings > Help and maintenance > Reset configuration* erases the server address and the accesses (the player identity, the pairing and the language are kept). Uninstalling the application erases everything it stored on the TV.

- **Error log:** the last errors and start-up events (60 lines at most), so that a crash leaves a trace. Addresses, names and keys are removed before a line is written.

## Diagnostic report (only if you ask for it)

*Settings > Help and maintenance > Diagnostic report* builds a report about the TV, the application, the connection to your servers (including whether the TV is wired or on Wi-Fi, without the network name, and how the audio arrived during the last playback) and its performance, and shows it to you. It holds no password, no key, no pairing code, no user name, no TV name, no light or scene name, no music title and no city; addresses are left out. The log lines are added only when the report has a point to check or an error.

Nothing is sent by the application. If you choose *Send to developer*, the TV opens a temporary page on your local network, shown as a QR code: you download the report on your phone or computer and attach it to an e-mail yourself. The page closes when you leave the window, and after 10 minutes at most; the report is then forgotten by the TV. The connection to this page is not encrypted (`http`).

If you send that e-mail, the developer receives your e-mail address with it. The e-mail is deleted as soon as the report has been saved from it. The report, which does not identify you, is kept without a set time limit, to fix problems.

## What the application sends, and to whom

| To | What | Why |
| --- | --- | --- |
| **Your Music Assistant server** (address you enter) | Your user name and password at sign-in, then the access token; player commands; the audio connection (Sendspin); the player name, which starts with `MoL-AndroidTV-Player_` followed by the TV name | Sign in, browse and play your music |
| **Your Home Assistant server** (optional, address you enter) | Your sign-in, then the refresh key; light and weather requests; if notifications are on, a permanent connection that reads them | Light scenes, weather and notifications |
| **Open-Meteo** (`open-meteo.com`, optional) | The city name you type to search, then the coordinates (about 1 km precision) of the city you choose | Weather on the clock screen. Used only if you choose a city; Home Assistant can provide the weather instead |
| **Servers hosting cover art** | The request for each cover image, from the TV | Show covers. The addresses come from your Music Assistant server |

Communications with your own servers use the address and security you configured: prefer `https://` addresses. A plain `http://` address sends your data, including your sign-in details, unencrypted over the networks it crosses. The application accepts `http://` only for an address of a home network (for Music Assistant, also of a private VPN): any other server must use `https://`. This exception exists because many home servers have no `https` certificate. A cover may also be loaded over `http://`, even from the Internet, if your Music Assistant server gives its address in that form; that request holds no sign-in details and no access key.

The application does **not** send data by itself to its developer, to Google, or to any advertiser. It has no analytics, automatic crash reporting or tracking. It does not read your contacts, camera, microphone or files.

Android, the Google Play Store and the web component of Android are provided by Google and follow its own privacy rules. If you agreed in Android to share usage and diagnostics data, Google collects information about crashes and performance. In Google Play, the developer can see statistics and crash reports, which show for example the device model, the Android version and the country.

## Music and content

The application plays what **your** Music Assistant server provides. It hosts no music. The streaming services, their accounts and their terms are those you configured in Music Assistant.

## Local network

To find your server, the application can search your local network (mDNS). It also opens a local audio connection used to send sound to the TV's player. Both stay on your network.

## Children

The application is a general-purpose music player and does not knowingly collect data about children.

## Your rights and contact

The developer holds no account and no personal data about you: an e-mail you send with a report is deleted once the report is saved. You control your data from the TV (reset) and from your own servers. For a question about this policy, contact the developer through the project page: https://github.com/JustKidding49/Music-On-Lan.

## Changes

If the application's data use changes, this policy is updated before the new version is released, with a new date.
