# Switching to this fork and back
This article documents how to install this fork instead of regular Bloxstrap and vice versa.
## Installing this fork
Download the [latest release](/its-mrarsikk/bloxstrap/releases/latest) and run it. Install the .NET runtime if you need to.

If you have Bloxstrap installed, you will see this popup:

![The installer has detected that you may be installing on top of a regular Bloxstrap install. If that is the case, click Yes to proceed.](https://github.com/user-attachments/assets/5be1ad9b-dddd-462b-b1e1-06d0fd1b8452)

Click Yes to proceed with the installation. In a second or two, the fork should open.

![screenshot of the launch menu](https://github.com/user-attachments/assets/184c4475-5283-49e5-95f1-66b3861922e3)

All settings that you had will remain intact.
## Switching to regular Bloxstrap
If you wish to go back to official Bloxstrap, simply download the [latest official release](/bloxstraplabs/bloxstrap/releases/latest) and run it. It will ask you to upgrade, and then replace the fork with itself.

> [!NOTE]
> The installer can show this error after finishing:
>
> ![System.Collections.Generic.KeyNotFoundException: The given key 'UI.Menu.Style.DisableV2' was not present in the dictionary.](https://github.com/user-attachments/assets/c583eaf4-eddd-4817-bd66-edf62f619a9b)
>
> **It is perfectly normal and does not affect the resulting installation.**

All the settings unique to the fork will still be in the configuration file. If you go back to the fork, they will automatically apply.
> [!IMPORTANT]
> However, the escape menu version setting will be reset due to official Bloxstrap having code that wipes it on launch.
## Troubleshooting
If you are having problems installing this fork, I recommend doing a clean install.
1. Delete Bloxstrap's files:
    Go to `%LOCALAPPDATA%\Bloxstrap` and remove all files **except `Settings.json` and `State.json`**. Those files manage your settings.
2. Run the installer:
    Run the installer you downloaded.
After this, you should be fine. If not, [open an issue](/its-mrarsikk/bloxstrap/issues).

