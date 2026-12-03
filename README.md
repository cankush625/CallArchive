# CallArchive

A privacy-first **local call recorder** for iOS, built with React Native. Recordings are stored on-device — no cloud, no third-party servers.

## Status

🚧 Early scaffold. Project bootstrapped with React Native 0.88.1 (TypeScript).

## Requirements

- Node >= 18
- Ruby + Bundler (for CocoaPods)
- Xcode (iOS toolchain)
- CocoaPods

## Getting started

```sh
# Install JS dependencies
npm install

# Install iOS native dependencies
bundle install
bundle exec pod install --project-directory=ios

# Start Metro
npm start

# Run on iOS simulator / device
npm run ios
```

## Project layout

- `App.tsx` — app entry component
- `ios/` — native iOS project (Xcode workspace, Podfile)
- `android/` — native Android project (not a current target)
- `__tests__/` — Jest tests

## Roadmap

- [ ] Audio capture & recording session handling
- [ ] On-device recording storage + playback
- [ ] Recordings list / archive UI
- [ ] Metadata (contact, duration, timestamp)
- [ ] Export / share
- [ ] Search

## License

TBD
