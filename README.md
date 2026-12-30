# Huddle: OAuth 2.0 and WebRTC in BSL

## Member and contribution
| Name | GitHub | Contribution |
|---|---|---|
| Mellow Nick E. Abalde | TODO | UI redesign, setup, testing, documentation |

## Setup
1. Install BSL v1.3.4.
2. Copy `config.example.bzg` to `config.bzg` and add your credentials. Never commit it.
3. Local HTTPS certificate:
   `mkdir -p cert && openssl req -x509 -newkey rsa:4096 -keyout cert/key.pem -out cert/cert.pem -sha256 -days 365 -nodes -subj "/CN=localhost"`
4. `bzg install`, then `bzg run`.
5. Open https://localhost.

Codespaces: set `baseUrl` and both redirect URIs to the public URL, then adjust the port and TLS lines in `app.bzg`.

## UI changes
- Login: split screen with Google and GitHub buttons.
- Call: responsive tile grid, name badges, avatar fallback, and red off states using `aria-pressed`:
```css
#video-toggle[aria-pressed=false]::before { content: "🚫 "; }
```
- Chat: own messages align right; on phones the panel opens from the Chat button.
```js
entry.className = user === selfUser ? "chat-entry mine" : "chat-entry";
```
- Backend: no changes to `app.bzg` (update this if you edit it for hosting).

## Terminal output
TODO: paste `bonezegei --version`, `bzg install`, `bzg run`.

## Screenshots
TODO: login, Google sign-in, GitHub sign-in, live call with chat.
