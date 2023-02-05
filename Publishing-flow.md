# :rocket: Publishing flow

> _Content are relevant for maintainers_

Since IIUM Schedule app is supported for multiple platforms (currently **Android**, **Web** & **Windows**), ensuring the release delivery to those platforms is crucial.

Before release, bump the version of the app in `pubspec.yaml` file. The versioning is based on [SemVer](https://semver.org/) _(kinda, read more [here](./Versioning)_). Also, update the Windows version in msix block and in the inno setup file.

A new release is created through the GitHub releases (applicable for both **pre-release** and **stable** release). Once the release is published, an [action](https://github.com/iqfareez/iium_schedule/actions/workflows/build_all.yml) will kick off to build the necessary artifacts.

The simplified action workflow is illustrated below:

```mermaid
flowchart TB
  A((Start))
  B[Build Android]
  D[Build Web]
  E[Build Windows]
  A-->B---C[/"apk(s)"/]
  B---F[/"aab*"/]-->K[Add to artifacts]
  A-->D-->G[Deploy to Firebase**]
  A-->E---H[/exe/]
  E---I[/msix/]
  C-->J
  H-->J
  I-->J[Add to release assets]
  G-->L
  K-->L
  J-->L((A))
```

Note:

- `* `: Skip if **pre-release** (no need to publish to Google Play Store).
- `**`: Hosting channel: `staging` if **pre-release** else `live`.

Stop here if the release is a **pre-release**. Otherwise, continue with the following steps.

---

Then, maintainers need to submit publishing to some platforms.

```mermaid
flowchart LR
    A((A))
    A-->B[Download .aab from <b>artifacts</b>]
    A-->C[Get .exe download link from <b>assets</b>]
    B-->D[Submit to <b>Google Play Store</b>]
    C-->E[Submit to <b>winget-pkgs*</b>]
    D-->F
    E-->F((Finish))
```

\*Submit to [winget-pkgs](https://github.com/microsoft/winget-pkgs) using [**wingetcreate**](https://github.com/microsoft/winget-create). Example command:

```ps
wingetcreate update MuhammadFareezIqmal.IIUMSchedule --version <versionnumber> --interactive
```

For some reason, submitting with architecture x86 will cause CI failing. To avoid this, change the architecture on both architecture to `x64`. [Here's some example](https://youtu.be/mTGUljXyODw).

Note that that once submitted, it will go through the approval process. So, the changes are not immediate (can be hours or days).

Finally, update the [website](https://iiumschedule.iqfareez.com/) with the latest information.

- [Release notes](https://iiumschedule.iqfareez.com/changelog)
  - Update release notes
  - Update version number (for general & Windows)
- [Downloads](https://iiumschedule.iqfareez.com/downloads)
  - No need to do anything, the links will be automatically fetched from the latest releases from GitHub.

Alhamdulillah, now you have completed the app releases.
