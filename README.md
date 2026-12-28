# Clip drawer

A clipboard history app for Windows, in one HTML file. Everything you copy becomes a card you can search, edit and paste again.

## What it does

- Keeps text, links, code, colours and pictures as cards, grouped by day
- Searches your clips, including the words inside pictures
- Picks out useful parts of a clip, such as links, emails, phone numbers, codes and amounts
- Joins several clips into one with a stack
- Keeps notes and collections, with templates that have blanks to fill in, such as `{name}`
- Copies text as upper case, lower case, title case or one line, and links without tracking
- Lets you pause recording, or never record chosen programs

## Try the preview

Download `index.html` and open it in a browser. You will see sample clips. Nothing is recorded or saved.

## Use it for real

Recording needs Windows and the Claude desktop app, because the page uses Claude's desktop features to reach the clipboard and save files. It does not record as a plain web page.

1. Publish `index.html` as an artifact in Claude.
2. Open the artifact in the Claude desktop app on Windows.
3. Choose **Install as app**, then **Start recording**, and allow access when asked.

## Keys

| Key | What it does |
| --- | --- |
| Alt+Shift+V | Opens the window from anywhere. If that is taken, it tries Alt+Shift+C, then Ctrl+Shift+F9 |
| Arrow keys | Choose a card |
| Enter | Copies the card, or pastes it if the shortcut opened the window |
| Ctrl+1 to Ctrl+9 | Takes one of the first nine cards |
| Ctrl+click | Adds a card to the stack |
| Ctrl+N | Starts a note |
| Delete | Removes the card |
| Esc | Clears the search or stack, or hides the window |

## Privacy

- **Clips are not encrypted.** They are saved as ordinary files in `%LOCALAPPDATA%\ClipDrawer` on your PC, so anyone who can open your Windows account can read them.
- The app has no code that uploads your clips.
- Copies that a program marks as private, as many password managers do, are skipped. A password copied from a program that does not mark it will be recorded.
- The app needs full access to your PC, and runs PowerShell in the background to watch the clipboard, paste, and read text in pictures.
- Loose clips are forgotten after 30 days by default. At most 1,000 loose clips are kept, including up to 200 pictures. Notes and collections stay until you delete them.

## Licence

MIT. See [LICENSE](LICENSE).
