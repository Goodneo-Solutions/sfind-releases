# sFind SDKs

sFind is Superroute's spatial search: it finds places by position, size, load, neighbours, area and distance, and turns sentences into search conditions.

[Download the current release](https://github.com/Goodneo-Solutions/sfind-releases/releases/latest). Check the archives against its SHA256SUMS.

- **Web**: `npm install https://github.com/Goodneo-Solutions/sfind-releases/releases/download/0.1.5/superrouteca-sfind-0.1.5.tgz`
- **Flutter**: extract `sfind_flutter-0.1.5.zip` beside your app's `pubspec.yaml` and run `flutter pub add sfind_flutter --path ./sfind_flutter`.
- **Without a network** (web only): the web package also searches in the browser itself.
- **Languages of the sentences**: English, Chinese (simplified and traditional), French, German, Spanish, Italian, Dutch, Portuguese, Serbian, Hungarian, Polish, Slovak and Czech.
- **Contents**: The web package and the Flutter client. The server is not included. The packages search on Superroute's Open Platform with your key, or on an sFind server.
- **Keys**: A key may read and change all your sites. Keep it on your own server and out of public pages.
- **State of 0.1.5**: The sentences have not been reviewed by native speakers of every language.

Guide: https://open.superroute.ca/developer/sfind

The [Superroute SDK License](LICENSE) applies. GitHub's automatic source archives contain only this information.
