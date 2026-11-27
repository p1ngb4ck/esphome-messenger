# esphome-messenger

## Purpose
`messenger`: texts, photos (also from a camera), voice messages, files and calls with Telegram, WhatsApp and
Facebook Messenger. Telegram works as a bot, through Home Assistant, or as a full user account through `mtproto`, an
MTProto client on the device (QR login, two-step password).

## How it works
- `messenger` talks to each platform per channel: `direct` (the bot / business API over HTTPS with `http_request`),
  `home_assistant` (through Home Assistant), or `account` (Telegram user account through `mtproto`).
- `mtproto` runs the MTProto protocol on the device (crypto, TL schema, sockets) and logs in by a QR code.
- Triggers (`on_message`, `on_file`, ...) and actions (`messenger.send_message`, `send_file`, ...) connect it to
  automations; optional storage (`spool_dir`), camera photos and microphone voice messages (Opus).
- Calls (Telegram `call:`, account transport) run through esp_peer; video calls use the camera's H.264 stream.

## Quick start
Chips: ESP32, ESP32-S2, ESP32-S3
Needs: [esphome-network](https://github.com/p1ngb4ck/esphome-network),
[esphome-audio](https://github.com/p1ngb4ck/esphome-audio),
[esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video),
[esphome-uart-tcp](https://github.com/p1ngb4ck/esphome-uart-tcp),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-messenger@main
    components: [messenger, mtproto]
  - {source: github://p1ngb4ck/esphome-network@main, components: [network, wifi]}
  - {source: github://p1ngb4ck/esphome-audio@main, components: [audio]}
  - {source: github://p1ngb4ck/esphome-esp-video@main, components: [runtime_image]}
  - {source: github://p1ngb4ck/esphome-uart-tcp@main, components: [socket]}
  - {source: github://p1ngb4ck/esphome-esp32-platform@main, components: [esp32]}
wifi:
http_request:
messenger:
  telegram:
    token: your-bot-token
  on_message:
    - logger.log: new message
```

A Telegram bot. As a user account: `mtproto:` with `api_id` / `api_hash` and `telegram: transport: account`. On an
ESP32-P4, WiFi needs `esp32_hosted` (esphome-network). `spool_dir` needs a storage (esphome-storage-interface).

## Main options

| Option | What it does | Default |
|---|---|---|
| [`telegram` / `whatsapp` / `facebook`](CONFIGURATION.md#messenger) | the channels | - |
| [`transport`](CONFIGURATION.md#channels) | `direct`, `home_assistant` or `account` (Telegram) | `direct` |
| [`token` / `allowed_chats`](CONFIGURATION.md#channels) | bot / access token; accepted chat IDs | - / all |
| [`default_chat`](CONFIGURATION.md#channels) | chat for actions without `chat_id` | `0` |
| [`spool_dir`](CONFIGURATION.md#messenger) | storage folder for outgoing and downloaded files | - |
| [`camera` / `microphone`](CONFIGURATION.md#messenger) | photos and video calls; voice messages | - |
| [`on_message` ...](CONFIGURATION.md#triggers) | triggers for messages, files, calls | - |
| [`mtproto: api_id` / `api_hash`](CONFIGURATION.md#mtproto) | Telegram API credentials for the account | - |

## Catalog
- Component `messenger`:
  [folder](https://github.com/p1ngb4ck/esphome-messenger/tree/main/esphome/components/messenger),
  [options](CONFIGURATION.md#messenger), [channels](CONFIGURATION.md#channels),
  [triggers](CONFIGURATION.md#triggers), [actions](CONFIGURATION.md#actions).
- Component `mtproto`:
  [folder](https://github.com/p1ngb4ck/esphome-messenger/tree/main/esphome/components/mtproto),
  [options](CONFIGURATION.md#mtproto).
- Branches: [main](https://github.com/p1ngb4ck/esphome-messenger/tree/main),
  [pr/mtproto](https://github.com/p1ngb4ck/esphome-messenger/tree/pr/mtproto),
  [pr/messenger](https://github.com/p1ngb4ck/esphome-messenger/tree/pr/messenger).
- Needed repos: [esphome-network](https://github.com/p1ngb4ck/esphome-network) (`network`, `wifi`),
  [esphome-audio](https://github.com/p1ngb4ck/esphome-audio) (`audio`),
  [esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video) (`runtime_image`; `camera` for photos and
  video calls), [esphome-uart-tcp](https://github.com/p1ngb4ck/esphome-uart-tcp) (`socket`),
  [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`); optional
  [esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface) (`spool_dir`).
- All topics together: `github://p1ngb4ck/esphome@dev`.

---

# Detailed version

`messenger`: a messenger app for ESPHome - send and receive texts, photos (also straight from a camera), voice
messages and files with Telegram, WhatsApp and Facebook Messenger, and make calls. Telegram works as a bot, through
Home Assistant, or as a full user account through `mtproto` - an MTProto client that runs on the device (QR login,
two-step password); calls run through esp_peer, video calls with the camera's H.264 stream.

## Examples

A Telegram bot that the device can write to and that can write to the device:

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-messenger@main
    components: [messenger, mtproto]
  - source: github://p1ngb4ck/esphome-network@main
    components: [network, wifi]
  - source: github://p1ngb4ck/esphome-audio@main
    components: [audio]
  - source: github://p1ngb4ck/esphome-esp-video@main
    components: [runtime_image]
  - source: github://p1ngb4ck/esphome-uart-tcp@main
    components: [socket]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

http_request:

messenger:
  id: chat
  telegram:
    token: !secret telegram_bot_token
    allowed_chats: "123456789"
    default_chat: 123456789
  on_message:
    - logger.log:
        format: "%s: %s"
        args: [sender.c_str(), text.c_str()]

button:
  - platform: template
    name: Say hello
    on_press:
      - messenger.send_message:
          text: Hello from the device
```

`http_request:` is required by `messenger`. `spool_dir` needs a storage
([esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)); `camera` comes from
[esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video).

Telegram as a user account (the device shows a QR code to scan in the Telegram app):

```yaml
mtproto:
  api_id: !secret telegram_api_id
  api_hash: !secret telegram_api_hash

messenger:
  telegram:
    transport: account
```

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option - channels and transports, voice messages, photos from a
camera, files and downloads, calls and video calls, all triggers and actions, `mtproto`.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `a5a75738ad`.

- `pr/mtproto` (chips: all; needs: `pr/esp32-loop-task-core`
  ([esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform))): `mtproto`: Telegram MTProto
  client (crypto, TL schema, QR login).
- `pr/messenger` (chips: all, camera H.264: ESP32-P4; needs: `pr/mtproto`, `pr/storage`
  ([esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface)); video calls: `camera` of
  [esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video)): `messenger`: the messenger app (Telegram,
  WhatsApp, Facebook Messenger; bot, Home Assistant or account transport; calls through esp_peer and the camera's
  H.264 stream).

Needed topic repos for main: [esphome-network](https://github.com/p1ngb4ck/esphome-network),
[esphome-audio](https://github.com/p1ngb4ck/esphome-audio),
[esphome-esp-video](https://github.com/p1ngb4ck/esphome-esp-video),
[esphome-uart-tcp](https://github.com/p1ngb4ck/esphome-uart-tcp),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform); for `spool_dir`
[esphome-storage-interface](https://github.com/p1ngb4ck/esphome-storage-interface).

All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).
- Third-party code keeps its own licence:
  - `mtproto/schema/`: Telegram's published TL schema.

## Thanks

`mtproto` is built from Telegram's published MTProto documentation and TL schema. Everyone this project builds on:
[ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Each `pr/` branch holds one part of this topic on top of upstream and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

| Branch | Based on |
|---|---|
| `pr/messenger` | `pr/mtproto`, `pr/storage` of p1ngb4ck/esphome-storage-interface |
| `pr/mtproto` | `pr/esp32-loop-task-core` of p1ngb4ck/esphome-esp32-platform |
