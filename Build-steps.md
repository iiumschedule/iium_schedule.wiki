## Prerequisites
Please make sure the tools to build the app are ready.
* [git](https://git-scm.com/downloads)
* [Flutter SDK](https://flutter.dev/docs/get-started/install)
* [Firebase CLI](https://firebase.google.com/docs/cli)

## Fork/clone the project
Clone the project to your local machine. If you are not familiar with git, you can use [GitHub Desktop](https://desktop.github.com/) to clone the project.

```bash
git clone https://github.com/iqfareez/iium_schedule.git
```

## Run app

### Android

Get dependencies
```bash
flutter pub get
```
Run the app
```bash
flutter run
```

### Web

Get dependencies
```bash
flutter pub get
```
Run the app
```bash
flutter run -d chrome --web-renderer canvaskit
```

Note: The `web-renderer` needs to be explicitly set to `canvaskit`. Some feature of the app may not working correctly in `html` renderer. See issue [#17](https://github.com/iqfareez/iium_schedule/issues/17).

### Windows

Get dependencies
```bash
flutter pub get
```

Run the app
```bash
flutter run -d windows
```

### iOS

Add iOS platform to the project
```bash
flutter create . --platforms=ios
```

I can't develop on iOS device due to resource constraints. You may need to follow https://docs.flutter.dev/get-started/install/macos#platform-setup to complete the setup and run the app.

If you have successfully run the app on iOS, please help to update this section or/and submit the pull request with the **iOS** project folder.