# Huddle: OAuth 2.0 and WebRTC in BSL

Huddle is a video call and chat app for up to eight people. Users sign in with Google or GitHub. It is built on the `msuiit-ph/BSL_OAuth_and_WebRTC` starter and runs on Bonezegei Scripting Language (BSL) v1.3.4.

## Group members and contributions
| Name | GitHub | Contribution |
|---|---|---|
| Mellow Nick E. Abalde | mellow-nick | UI redesign, setup, testing, documentation |
| Jann Wim Nickole H. Manalastas | jann222003 | UI redesign, setup, testing, documentation |
| Jethro M. Marata | JETHRO MARATA | UI redesign, setup, testing, documentation |
| Lover Theo C,Tyco| Rocklee Tayco | UI redesign, setup, testing, documentation |
| ARLYN JEAN MAHAWAN | README | UI redesign, setup, testing, documentation |
| Israel H. Tan| BeTan-17548 | UI redesign, setup, testing, documentation |



## Setup (GitHub Codespaces)
1. Install BSL v1.3.4:
   ```bash
   wget https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb
   sudo apt update && sudo apt install -y ./Bonezegei-x86.deb
   ```
2. Run `bzg install`.
3. Copy `config.example.bzg` to `config.bzg`. Never commit `config.bzg`.
4. In `config.bzg`, replace `https://localhost` with `https://<codespace-name>-8080.app.github.dev` in all three places, then add the OAuth client IDs and secrets.
5. Register these redirect URIs:
   - Google: `<your URL>/google-callback`
   - GitHub: `<your URL>/github-callback`
6. Run `bzg run`, then set port 8080 to Public in the Ports tab.

Codespaces provides HTTPS, so no certificate is needed. To run on `https://localhost` instead, generate a certificate in `cert/`, change the port in `app.bzg` to 443 and put back the starter's `server.enableTLS(certificatePath, privateKeyPath)` check before `server.run()`.

## UI changes (`public/index.html`)
**Login:** split screen with branding, provider buttons with icons, a loading spinner and an error banner.

**Video call:** the header shows the call status, user and log out button. The tiles resize to fit the number of people:
```js
for (let columns = 1; columns <= count; columns++) {
  const rows = Math.ceil(count / columns);
  best = Math.max(best, Math.min((width - gap * (columns - 1)) / columns,
    (height - gap * (rows - 1)) / rows * 16 / 9));
}
```
The person speaking gets an outline and a badge, based on the loudness of each audio stream. When someone turns off their camera or microphone, their browser tells the others, so an avatar or a muted icon appears:
```js
sendSignal(id, { type: "state", video: enabled.video ? "on" : "off", audio: enabled.audio ? "on" : "off" });
```

**Chat:** message bubbles with avatars, with own messages on the right. On phones, chat is a slide-up panel with an unread count:
```js
entry.className = user === selfUser ? "chat-entry mine" : "chat-entry";
```

## Backend changes (`app.bzg`)
- The server uses port 8080 without `enableTLS`, because Codespaces handles HTTPS.
- Keep-alive is set to 0, because login redirects stayed open when it was on.
- The Codespaces proxy can change the browser's `Origin` header to localhost, which made the starter reject calls and logouts. `isAllowedOrigin()` accepts both the public URL and localhost.

## Terminal output
```
$ bonezegei --version
Bonezegei Script Interpreter v1.3.4
Author: Jofel A. Batutay (Bonezegei)
Build Version: v1.3.4a (New Repo)
Platform: Linux
```
TODO: paste `bzg install` and `bzg run`.

## Screenshots
TODO: login screen, Google sign-in, GitHub sign-in, live call with chat.
[ezyZip.zip](https://github.com/user-attachments/files/37024818/ezyZip.zip)
