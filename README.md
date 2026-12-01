# Fabbit downloads

Fabbit is a desktop application for fabrication planning, wafer execution and lab
notes, with a phone companion. This repository contains public test downloads and
the update catalog. The application source is maintained separately.

## Download

Choose an available version from [Releases](https://github.com/rhlshrsth/Fabbit_downloads/releases).
Download its `Fabbit-Test-…-macOS-arm64.dmg`, open it, and drag **Fabbit Test.app**
to Applications. These builds support Apple Silicon Macs. Intel Mac and Windows
packages are not published here yet.

These are pilot/test builds, ad-hoc signed and not notarized by Apple. If macOS
blocks opening the downloaded app, review it under System Settings → Privacy &
Security. Do not disable system security protections. macOS compatibility beyond
the build host still needs testing.

## Updates

In Fabbit Test, choose **Help → Check for updates…**. From 0.1.0a4, the public
catalog is preconfigured. A previously chosen local folder remains selected;
click **Public releases** to switch. For 0.1.0a3, enter this address once:

`https://raw.githubusercontent.com/rhlshrsth/Fabbit_downloads/main/updates.json`

Select the newest or another available version. Fabbit verifies the download,
closes documents through its normal save flow, replaces its application bundle,
and reopens. Cancelling a document close cancels installation. Your workspace and
sign-in profile are not replaced; the previous application is retained for manual
recovery. Older versions may not support newer workspace formats, so back up
important workspaces before downgrading.

Checksums detect changed/incomplete downloads; they do not establish publisher
identity independently. Use only trusted download sources. Installing an update
requires a writable application location and a normal packaged-app launch.

The catalog lists published DMGs only. No workspace records, saved sessions,
photos, or user credentials are stored in this repository.
