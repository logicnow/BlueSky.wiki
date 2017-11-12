The BlueSky client installer should include keys specific to your BlueSky server. (TODO: packaging instructions)
You may deploy the installer via ARD or any other means that support pkg format.

It installs:
- BlueSky “bluesky” unprivileged user account – we create a service user account for the proposes of running BlueSky. It is password-less so no one can log in as this user.
- /var/bluesky – this is where we put just about everything. It’s also the home folder for the BlueSky user account. The user account must own this folder.
- /Library/LaunchDaemons/com.solarwindsmsp.bluesky.plist – this daemon starts BlueSky and checks to see that it is running and connected
- /Library/LaunchDaemons/com.solarwindsmsp.bluesky.helper.plist – there are a few tasks that BlueSky needs to do with privileges. This allows those commands to execute as root.