Gitpod is a **dev environment as a service** platform, allow you to quickly develop applications without setup the code editor, tools, dependencies etc.

_The development environment is particularly limited. You can only develop for Flutter web. See [here](<https://code.visualstudio.com/docs/remote/codespaces#:~:text=Flutter%20(and%20Flutter%20development%20overall)>)._

## Getting started

Click on **Open on Gitpod** button from the [README](https://github.com/iqfareez/iium_schedule#construction). Login to Gitpod and wait for the prebuild to complete.

![Screenshot 2022-09-15 145049](https://user-images.githubusercontent.com/60868965/190338126-c02ea49c-7f58-485a-b83e-6a2b30d74fb3.jpg)

To verify Flutter is ready on our remote machine, run:

```
flutter doctor
```

Output will look something like this

```bash
Doctor summary (to see all details, run flutter doctor -v):
[✓] Flutter (Channel stable, 3.3.0, on Ubuntu 20.04.4 LTS 5.15.0-47-generic, locale en_US.UTF-8)
[✓] Android toolchain - develop for Android devices (Android SDK version 31.0.0)
[✓] Chrome - develop for the web
[✓] Linux toolchain - develop for Linux desktop
[!] Android Studio (not installed)
[✓] Connected device (2 available)
[✓] HTTP Host Availability

! Doctor found issues in 1 category.
```

## Running app

Open **pubspec.yaml** file, and click **Get packages**. (or run `flutter pub get` manually)

![Screenshot 2022-09-15 150447](https://user-images.githubusercontent.com/60868965/190338427-f97ccf5d-6dba-4f43-8329-3b5f6b0c0acd.jpg)

To start development, we can run our app on web:

```bash
flutter run -d web-server
```

After successful build, it will output something like this:

```bash
Launching lib/main.dart on Web Server in debug mode...
Waiting for connection from debug service on Web Server...         33.3s
lib/main.dart is being served at http://localhost:41219
The web-server device requires the Dart Debug Chrome extension for debugging. Consider using the Chrome or Edge devices for an improved
development workflow.

🔥  To hot restart changes while running, press "r" or "R".
For a more detailed help message, press "h". To quit, press "q".
```

Notice that it says our app is served at `http://localhost:41219`. Take note on the port, in this case the app is running on port `41219`.

![Screenshot 2022-09-15 150504](https://user-images.githubusercontent.com/60868965/190338192-92a4c0d6-a31e-49ac-aeab-22229e4c0210.jpg)

So, on the sidebar of the editor, click on **Remote Explorer** and find the correct port. By default, the port is private, to make it public (so that we can access), click on the lock icon.

![Screenshot 2022-09-15 150516](https://user-images.githubusercontent.com/60868965/190338222-e03b4d39-a719-4637-8c4d-3c71ff0d5fce.jpg)

After the port become public, click on the globe icon to launch our web app in the new tab.

## Develop

Make change to the code, save it and type `r` on the console to **hot reload** the app. (You may need to refresh the running app to see changes)
