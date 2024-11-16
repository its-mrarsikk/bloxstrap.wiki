# General feature overview
This fork adds additional features not present in Bloxstrap.
## Escape menu version
The setting to change the version of the escape menu was removed in [Bloxstrap v2.8.1](bloxstraplabs/bloxstrap/releases/tag/v2.8.1) due to it being unstable. This fork brings it back.
> [!WARNING]
> This feature is unstable due to Roblox making breaking changes, which is why it was removed from Bloxstrap. Expect it to break with any update of Roblox.

<img src="https://github.com/user-attachments/assets/878b3dc1-77cc-414d-ac32-bde5209e62fb" alt="New UI" width="10%" height="20%">
<img src="https://github.com/user-attachments/assets/3134546d-090c-45f7-9967-3e5f2991fdfc" alt="Old UI" width="10%" height="20%">

*Comparison of the new Chrome UI and old UI*

For more information, read the [wiki article on Fast Flags](/bloxstraplabs/bloxstrap/wiki/A-guide-to-FastFlags#escape-menu-version).
## Custom group for GUI hiding
[GUI hiding](/bloxstraplabs/bloxstrap/wiki/A-guide-to-FastFlags#gui-hiding) in Bloxstrap did not have a preset for the group you need to be in to unlock it. It was possible with the flag editor, but this fork makes it a setting. Go to Configure Bloxstrap > Engine Settings and scroll down:

![GUI hiding group setting](https://github.com/user-attachments/assets/bee54132-064f-4931-80cf-2eda71d0eaa9)

> [!TIP]
> To get the ID of a group, navigate to their page. The address bar will look like this:
> ```
> https://www.roblox.com/groups/xxxxxxxxx/Group-Name
> ```
> Copy the numbers between `groups/` and `/Group-Name` **without the slashes**. You now have the group's ID!
