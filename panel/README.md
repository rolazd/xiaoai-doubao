# Switch between Doubao and Gemini Live on a LAN

> **用之前先看**
>
> - 这部分由网友 [lazyalex616](https://github.com/lazyalex616) 贡献，仓库作者没有在真机上验证过。v0.1.0 安装包里没有它，要自己编译 main 才能用。
> - **Gemini 只给成年人用。** 谷歌的[附加条款](https://ai.google.dev/gemini-api/terms)要求使用者满 18 岁，不能用在面向 18 岁以下、或者他们很可能会用到的服务里，而且只能在[开放地区](https://ai.google.dev/gemini-api/docs/available-regions)使用（2026 年 12 月 31 日查看时，列表里没有中国大陆）。能不能用，请自己对照条款确认。音箱是给孩子用的，请选豆包。
> - 选 Gemini 时，说的话会发给谷歌。
> - 接上网关后不能开记忆后台，认孩子、家长页和儿童英语玩伴的提示词都不起作用。
> - 面板没有登录，同一个局域网里的人都能改设置，只在自己信得过的家庭网络里用。
> - 面板上的“唤醒灵敏度”暂时不起作用，要等 [#20](https://github.com/rolazd/xiaoai-doubao/pull/20) 改好。

This optional gateway serves one speaker. The speaker still handles wake detection and playback. It sends a v3 WebSocket stream to the gateway, which opens one connection to the selected provider for that conversation. Switching models takes effect on the next call. The existing direct connection works without this directory.

## Run the gateway

The console listens on `http://<LAN_IP>:18761` on a trusted `192.168.x.0/24` network. It has no login. Anyone on that subnet can change settings and the browser sends edits over HTTP. The device endpoint uses TLS on port 18762 and a separate device token. The console returns only the presence of provider keys. You can also provision them in `settings.json` before startup.

Use a private deployment directory separate from the checkout. Copy `compose.yaml` there and put `server.py`, `doubao.py`, `gemini.py`, `index.html`, `panel.css` and `panel.js` in `app/`. Put the NAS IPv4 address in `.env` as `LAN_IP=...`. Supply `aiohttp==3.14.5` and its dependencies in `pylib/` for Python 3.12 on the container architecture. For example, from the deployment directory:

```sh
docker run --rm -v "$PWD/pylib:/pylib" python:3.12-slim python -m pip install --target /pylib aiohttp==3.14.5
```

The container runs as UID 10001. Give it a private `state/` directory (0700) with these files, owned by that UID:

- `device`: 64 random lowercase hexadecimal characters, also provisioned on the speaker. An optional final newline is accepted.
- `relay.crt` and `relay.key`: a dedicated TLS certificate and its private key. Use the LAN IPv4 address as the common name and as both an IP and a DNS subject alternative name for the two embedded TLS clients. Only the public certificate goes to the speaker.
- `settings.json`: the initial contents below. Keep the token, private key and settings at mode 0600. The Doubao search key is separate from the voice key.

```json
{
  "revision": 1,
  "provider": "doubao",
  "search": false,
  "search_type": "default",
  "sensitivity": "high",
  "keys": {"doubao": "", "gemini": "", "search": ""},
  "native_reply_modes": {"color_temp": "stock", "brightness": "stock", "lighting": "stock", "volume": "stock", "alarm_volume": "stock"}
}
```

Run `docker compose up -d` and open the console at the literal LAN address. Select the provider, supply its key and save. A second editor using an old revision gets a conflict and can reload. A compatible speaker reports its applied revision and capabilities; pending wake sensitivity changes wait until the speaker is idle.

## Speaker protocol

The matching OH2P relay client uses `POST /device/settings` (Bearer device token) and `wss://<LAN_IP>:18762/device/live` (`X-Api-Key` device token). An unmodified direct client does not contact the gateway. The first WebSocket frame is `session.create`. The speaker advertises local actions with `session.local_volume` and requests conversation continuity with `session.resume`. The gateway translates Gemini Live audio and events into the same v3 messages consumed by the client. Device actions use `local.volume.request` and `local.volume.result` with matching call IDs. An accepted light request confirms submission only.

Doubao uses Seeduplex `1.2.6.1`. Gemini uses `gemini-live-1` or `gemini-4-live` when available to the configured project. A Gemini resumption handle stays in memory for at most an hour and is scoped to the speaker, setup and key. The gateway keeps daily usage totals in `usage.sqlite`. Cost estimates exclude credits and search fees; incomplete usage is marked in the console. It stores neither audio nor transcripts. A provider failure ends the call without switching providers.

## Offline tests

From the repository root, with Python 3.12 and aiohttp installed:

```sh
python -m unittest panel.test_server panel.test_doubao panel.test_gemini
node --check panel/panel.js
```

The tests use temporary state, local requests and simulated provider messages. They do not require a speaker or a cloud account.
