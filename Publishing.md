> _Content are relevant for maintainers_

Since IIUM Schedule app is supported for multiple platforms (currently **Android**, **MacOS** & **Windows**), ensuring the release delivery to those platforms is crucial.

Before release, bump the version of the app in `pubspec.yaml` file. The versioning is based on [SemVer](https://semver.org/) _(kinda, read more [here](https://github.com/iiumschedule/iium_schedule/wiki/Versioning#examples)_). Also, update the Windows version in msix block and in the inno setup file.

A new release is created through the GitHub releases (applicable for both **pre-release** and **stable** release). Example (use `version` from pubspec.yaml as the version tag):

```pwsh
gh release create 1.4.8+47 
```

Once the release is **published**, an action ([`build_all.yml`](https://github.com/iqfareez/iium_schedule/actions/workflows/build_all.yml)) will automatically triggered to build the necessary artifacts.

Below is visualized flow of the release process:

```mermaid
flowchart TB
  A((Start))
  B[Build Android]
  D[Build Mac OS]
  E[Build Windows]
  A-->B---C[/"apk(s)"/]
  B---F[/"aab*"/]-->K[Upload to Google Play*]
  A-->D-->G[/dmg/]
  A-->E---H[/exe/]
  E---I[/msix/]
  C-->J
  H-->J
  I-->J
  G-->J[Add to release assets]
  K-->L
  J-->L((A))
```

Note:

- `* `: Skip if **pre-release** (no need to publish to Google Play Store).

Stop here if the release is a **pre-release**. Otherwise, continue with the following steps.

---

Then, maintainers need to submit publishing to some platforms.

```mermaid
flowchart LR
    A((A))
    A-->|Android| B[Open <b>Google Play Store</b> to complete the releases]
    B-->F
    A-->|Windows| E[Submit to <b>winget-pkgs*</b>]
    E-->F
    A-->|MacOS| D[Update Homebrew Cask]
    D-->F((Finish))
```

### Submit to Winget

> See this [link](https://youtu.be/WUhyH1DZgzc) for a quick video walkthrough.

Submit to [winget-pkgs](https://github.com/microsoft/winget-pkgs) using [**wingetcreate**](https://github.com/microsoft/winget-create). Example command:

```ps
wingetcreate update MuhammadFareezIqmal.IIUMSchedule --version <versionnumber> --interactive
```

> [!NOTE]
> Replace `<versionnumber>` with the Windows release version number convention. Read more [here](https://github.com/iiumschedule/iium_schedule/wiki/Versioning#examples).

Paste the .exe release link when asked. Paste the same link for both installers.

![wingetcreate iiumschedule](https://github.com/user-attachments/assets/1e5d7125-aaea-40c7-aa9f-ddb8340ae529)

For some reason, submitting with architecture x86 will cause CI failing. To avoid this, change the architecture for both installers to `x64`.

Note that that once submitted, it will go through the approval process. So, the changes are not immediate (can be hours or days). See previous PR submissions [here](https://github.com/microsoft/winget-pkgs/pulls?q=is%3Apr+author%3A%40me+is%3Aclosed).

### Update Homebrew formula

Simply run the [Update IIUMSchedule Cask](https://github.com/iiumschedule/homebrew-iiumschedule/actions/workflows/update_cask.yml). It will fetches the latest release tag and update the Homebrew formula.

Finally, update the [website](https://iiumschedule.iqfareez.com/) with the latest information.

- [Release notes](https://iiumschedule.iqfareez.com/changelog)
  - Add new release notes
- [Downloads](https://iiumschedule.iqfareez.com/downloads)
  - No need to do anything, the links will be automatically fetched from the latest releases from GitHub.

Alhamdulillah, now you have completed the app releases.
