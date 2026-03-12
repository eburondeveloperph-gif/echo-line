# Phonycol LiveKit Setup

This workspace now contains a shared LiveKit project with:

- `agent-node/`: Node.js voice agent backend based on `livekit-examples/agent-starter-node`
- `web/`: React web client based on `livekit-examples/agent-starter-react`
- `mobile-app/`: Flutter mobile client based on `livekit-examples/agent-starter-flutter`
- `mobile/`: local `client-sdk-flutter` checkout used by `mobile-app` as a path dependency
- `agent/`: untouched Python starter clone kept from the earlier setup pass

## Agent behavior

The Node agent is configured as `Riley-12e4` and uses:

- STT: `deepgram/nova-3`
- LLM: `google/gemini-3-flash`
- TTS: `cartesia/sonic-3`
- Voice: `228fca29-3a0a-435c-8728-5cb483251068`
- Ambient background audio: `OFFICE_AMBIENCE`

Its prompt is customized for Morgan, the GrowthPartners business development assistant.

## Local run order

1. Start the Node agent:

```bash
cd /Users/master/phonycol/agent-node
pnpm install
pnpm run download-files
pnpm run dev
```

2. Start the web client and token endpoint:

```bash
cd /Users/master/phonycol/web
pnpm install
pnpm dev
```

3. Start the Flutter app:

```bash
cd /Users/master/phonycol/mobile-app
flutter pub get
flutter run
```

## Mobile token endpoint

`mobile-app/.env` points to `http://127.0.0.1:3000/api/token`, which works for macOS and the iOS simulator when the Next app is running locally.

For Android emulator, change it to:

```env
LIVEKIT_TOKEN_ENDPOINT=http://10.0.2.2:3000/api/token
```

For a real phone, point it to your machine's LAN IP and ensure the phone can reach that host.
