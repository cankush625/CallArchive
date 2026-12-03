# CallArchive

A personal **call recorder and archive** for iOS, built with React Native.

> **Important:** CallArchive records **VoIP calls** (calls routed over the internet), **not standard cellular/SIM calls.** See [Why VoIP](#why-voip-and-not-regular-cellular-calls) below — this is an iOS platform constraint, not a design choice.

## Status

🚧 Early scaffold, mid-pivot. Bootstrapped with React Native 0.88.1 (TypeScript). The product direction changed once it became clear that recording cellular calls is impossible on iOS; see below.

## Why VoIP, and not regular cellular calls?

On a non-jailbroken iPhone, **no third-party app can record standard cellular phone calls** — not even via Xcode sideloading:

- When a cellular call connects, iOS hands exclusive control of the call audio to the system Phone/`mediaserverd` process and tears down any third-party `AVAudioSession`.
- The private entitlements needed to tap call/baseband audio (`com.apple.private.coretelephony`, system AudioUnit taps) are Apple-signed; a personal or paid Apple Developer certificate cannot mint them.
- Built-in recorders (Samsung, Pixel, Apple's own iOS 18.1 feature) work only because they are **privileged first-party system apps** — a privilege deliberately withheld from third parties. Jailbreak tweaks only work on old iOS (<18).

The portable, lawful way for a third-party app to record calls is therefore **VoIP**: route the call over data so the app owns the audio stream and can record it.

## Architecture

- **VoIP over the internet.** Calls travel over mobile data (4G/5G/3G) or Wi-Fi — not the SIM voice channel. An internet connection is **required**; bandwidth needs are small (~30–100 kbps per call), but latency/jitter/packet-loss govern quality.
- **Provider-abstracted capture layer.** A vendor-neutral `CallProvider` interface (place/receive call, call state, retrieve recording) keeps the app from being locked to one telephony vendor. Concrete vendors are adapters behind it.
- **India-licensed provider.** For domestic India calling, Twilio cannot legally bridge VoIP to the domestic phone network (outbound to +91 only from international numbers). An **India-licensed CPaaS** (e.g. Exotel, Ozonetel, Plivo, TeleCMI, Knowlarity) is required to legally connect IP↔domestic PSTN and record. Most are paid / business-KYC / sales-led rather than free self-serve.
- **Recording consent.** Like Apple's and Google's own recorders, the app announces recording to all parties — required by two-party-consent jurisdictions.

## Requirements

- Node >= 22.11
- Xcode (iOS toolchain) + CocoaPods
- Ruby + Bundler (for CocoaPods via `bundle`)
- An account with an India-licensed VoIP provider, plus a small backend for access tokens / call control / recording webhooks
- A **real iOS device** for meaningful testing — a calling app cannot be validated in the Simulator (no cellular, no real call audio)

## Getting started

```sh
# Install JS dependencies
npm install

# Install iOS native dependencies
bundle install
bundle exec pod install --project-directory=ios

# Start Metro
npm start

# Run on a real iOS device (Simulator cannot place real calls)
npm run ios
```

## Project layout

- `App.tsx` — app entry component
- `ios/` — native iOS project (Xcode workspace, Podfile)
- `android/` — native Android project (not a current target; note third-party call recording is also restricted on modern Android)
- `__tests__/` — Jest tests

## Roadmap

Capture (the pivot):

- [ ] Provider-abstracted VoIP call layer — vendor-neutral interface
- [ ] Select & integrate an India-licensed VoIP provider
- [ ] Backend: access-token, call-control & recording-webhook service
- [ ] CallKit integration for native call UX
- [ ] Call recording pipeline (capture + persist raw audio)
- [ ] In-call recording consent & disclosure

Archive (operates on recordings, independent of how they are captured):

- [ ] On-device recording storage + playback
- [ ] Recordings list / archive UI
- [ ] Metadata (contact, duration, timestamp)
- [ ] Export / share
- [ ] Search

## License

TBD
