# Changelog

## 1.4.12

- Update Home Assistant base image 3.24 → 3.25.

## 1.4.11

- Update github.com/petermattis/goid v0.0.0-20261221114632-1a8edc42c58b → v0.0.0-20261228125931-fce0e5ba4d8e.
- Update github.com/tidwall/gjson v1.21.3 → v1.22.2.
- Update github.com/tidwall/match v1.2.0 → v1.2.3.
- Update github.com/tidwall/pretty v1.3.1 → v1.4.0.
- Update golang.org/x/exp v0.0.0-20261218190411-d2ce13eaf1d9 → v0.0.0-20261221221335-b60be12c2001.

## 1.4.10

- Update github.com/petermattis/goid v0.0.0-20261216001037-62aa10022a66 → v0.0.0-20261221114632-1a8edc42c58b.
- Update golang.org/x/exp v0.0.0-20261214193729-c46b427933ef → v0.0.0-20261218190411-d2ce13eaf1d9.

## 1.4.9

- Update mautrix-go v0.33.0 → v0.34.0.
- Update github.com/petermattis/goid v0.0.0-20261202000921-637b57f4e54c → v0.0.0-20261216001037-62aa10022a66.
- Update go.mau.fi/util v0.11.1 → v0.12.0.
- Update golang.org/x/crypto v0.61.0 → v0.62.0.
- Update golang.org/x/exp v0.0.0-20261211212107-2c960c75c82f → v0.0.0-20261214193729-c46b427933ef.

## 1.4.8

- Update github.com/mattn/go-sqlite3 v1.14.53 → v1.14.55.
- Update golang.org/x/crypto v0.60.0 → v0.61.0.
- Update golang.org/x/exp v0.0.0-20261206190424-7640f1e0f9bf → v0.0.0-20261211212107-2c960c75c82f.
- Update golang.org/x/net v0.63.0 → v0.65.0.
- Update golang.org/x/sys v0.50.0 → v0.51.0.
- Update golang.org/x/text v0.44.0 → v0.45.0.

## 1.4.7

- Update github.com/petermattis/goid v0.0.0-20261130150734-ea4830277a12 → v0.0.0-20261202000921-637b57f4e54c.
- Update github.com/tidwall/gjson v1.20.7 → v1.21.3.
- Update github.com/tidwall/sjson v1.2.11 → v1.2.12.
- Update golang.org/x/crypto v0.59.0 → v0.60.0.
- Update golang.org/x/exp v0.0.0-20261128033645-f63ec7c7eed0 → v0.0.0-20261206190424-7640f1e0f9bf.

## 1.4.6

- Update github.com/petermattis/goid v0.0.0-20261109124353-7cfa343ad0ab → v0.0.0-20261130150734-ea4830277a12.
- Update github.com/tidwall/gjson v1.20.4 → v1.20.7.
- Update github.com/tidwall/pretty v1.3.0 → v1.3.1.
- Update github.com/tidwall/sjson v1.2.9 → v1.2.11.
- Update golang.org/x/exp v0.0.0-20261113113407-e3970619a1a4 → v0.0.0-20261128033645-f63ec7c7eed0.
- Update golang.org/x/net v0.62.0 → v0.63.0.

## 1.4.5

- Update mautrix-go v0.32.0 → v0.33.0.
- Update github.com/tidwall/gjson v1.20.2 → v1.20.4.
- Update go.mau.fi/util v0.11.0 → v0.11.1.
- Update golang.org/x/crypto v0.58.0 → v0.59.0.
- Update golang.org/x/exp v0.0.0-20261109185158-a52e3aef5920 → v0.0.0-20261113113407-e3970619a1a4.

## 1.4.4

- Update github.com/mattn/go-sqlite3 v1.14.52 → v1.14.53.
- Update github.com/petermattis/goid v0.0.0-20261102161117-2a3fffa09998 → v0.0.0-20261109124353-7cfa343ad0ab.
- Update github.com/tidwall/gjson v1.20.0 → v1.20.2.
- Update github.com/tidwall/pretty v1.2.2 → v1.3.0.
- Update github.com/tidwall/sjson v1.2.5 → v1.2.9.
- Update golang.org/x/exp v0.0.0-20261014143641-f0251eb4aa3e → v0.0.0-20261109185158-a52e3aef5920.
- Update golang.org/x/sys v0.49.0 → v0.50.0.
- Update golang.org/x/text v0.43.0 → v0.44.0.

## 1.4.3

- Update github.com/petermattis/goid v0.0.0-20260918085751-abfca077860b → v0.0.0-20261102161117-2a3fffa09998.
- Update golang.org/x/net v0.61.0 → v0.62.0.

## 1.4.2

- Update github.com/mattn/go-colorable v0.1.14 → v0.1.16.
- Update github.com/mattn/go-isatty v0.0.20 → v0.0.24.
- Update github.com/tidwall/match v1.1.1 → v1.2.0.
- Update github.com/tidwall/pretty v1.2.1 → v1.2.2.

## 1.4.1

- Update Home Assistant base image 3.22 → 3.24.

## 1.4.0

- Minecraft requests go to the Minecraft Bedrock add-on over MQTT, with
  credentials from Home Assistant: no more `minecraft_key` or
  `minecraft_url` to set (needs the Mosquitto broker add-on).

## 1.3.0

- Minecraft roles in plain words: "add Steve as operator", "make Steve a
  user", "make Steve a visitor" (visitors can only look around).
- The bot can only change Minecraft players added from chat; players added
  in the Minecraft panel or before are refused, so a helper can't demote or
  remove them.

## 1.2.0

- Ask for a password reset in a shared room (such as a family chat) and the
  bot now does it, posting the new password in the Password helpers room
  with a mention of you, and only "Done" in the shared room.

## 1.1.0

- Talk to the bot in any encrypted room: start a message with its name
  ("@Helper add Steve", "Helper: list", "Helper" for help). `!` commands
  still work.
- It joins rooms when a listed helper invites it, and declines other
  invites.
- New passwords are only posted where everyone may see them: the Password
  helpers room, or a room whose members (including invited ones) can all
  reset passwords.
- Fix: the bot can replace its encryption identity if its data is lost
  (Continuwuity needs the password confirmation in the current format).

## 1.0.1

- Fix: saving the configuration failed with "expected a URL" while the
  optional `matrix_url` and `minecraft_url` were empty (their default).

## 1.0.0

- First release: helpers can reset forgotten passwords with
  `!reset-password @name` in the bot's end-to-end encrypted Server helpers
  room, from verified devices only. Built on mautrix-go v0.32.0.
- Helpers with the `minecraft` permission can allow, promote and remove
  Minecraft players by gamertag in a separate encrypted Minecraft helpers
  room (with the Minecraft Bedrock add-on from this repository).
- Each permission has its own room, so Minecraft helpers never see
  passwords.
