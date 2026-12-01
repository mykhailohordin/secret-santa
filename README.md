# 🎅 Secret Santa

**Live:** https://mykhailohordin.github.io/secret-santa/ · **Hosting a game?** See the [Host Guide](HOST_GUIDE.md).

A single HTML page with no backend. The whole game lives in the link after `#`.
Languages: English / Українська / 日本語. The language comes from the browser (participants get the language set for them by the organizer). There is a switcher at the top, and the choice is remembered.

## How to play

1. The organizer enters a title, a budget (amount + currency), a date and the participants (3–20).
   - The flag next to each player is their nationality (🇺🇦 / 🇯🇵 / 🌐 unknown). Their message and personal link will be in that language; 🌐 means everything in English.
   - The 🚫 button sets exclusions (couples, relatives): marked people never draw each other, in either direction.
   - Then press "Shuffle".
2. The organizer page opens. **Bookmark it and don't share it**: it contains every PIN and reopens the page with all messages at any time.
3. Edit the message template if you like (`{name} {link} {pin} {title} {budget} {date}`, one per language) and watch the preview. A line whose placeholder is empty is dropped.
4. Send each participant their message: copy the message, copy the personal link, or use "Share" on a phone.
5. A participant opens their **personal link** and sees the result right away. There is also a common link where the participant types the PIN by hand.

## How it works

- Hash formats:
  - `#<game>`: common link.
  - `#<game>.<PIN>.<lang>`: personal link.
  - `#<game>~<organizer data>`: organizer page.
- Game = base64url(JSON) with a salt, the organizer's language, budget, date, note and encrypted entries.
- Each entry is `{giver, receiver}`, encrypted with AES-256-GCM using a key derived from the PIN (PBKDF2-SHA256, 200,000 iterations).
- PIN = 8 characters from a 31-character alphabet (no I/L/O/0/1), ≈ 8·10¹¹ combinations, so it can't be brute-forced.
- Entries are padded to the same length and shuffled, so pairs can't be guessed from name length or order.
- Browsers never send the part after `#` to the server, so GitHub Pages never sees game data.

## Deploy to GitHub Pages

Upload `index.html` (and this README) to the repository, then go to Settings → Pages → Source: `main` / root. A minute later the site is live at `https://<user>.github.io/<repo>/`. To update, upload a new `index.html` the same way.

## Limitations

- **Maximum 20 participants.** The whole game is embedded in every personal link, so links grow with each player. With 20 players and long names the message is up to ~7,400 characters. That fits LINE (~10,000); Telegram (4,096) fits only with short names.
- A personal link grants access to the result: anyone it's forwarded to can see it too.
- The organizer knows all PINs and could technically peek at anyone's result.
- Re-shuffling creates a new game: old links and PINs won't work for the new draw.
- Requires HTTPS or localhost (Web Crypto).
