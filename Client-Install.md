To install:

1. clone the Client folder of the git repo to a workstation in the folder /var/bluesky.
2. rsync the contents of the server's /usr/local/bin/client-files on top of the workstation's /var/bluesky.
3. run `sudo /var/bluesky/helper.sh` and it will take care of setting permissions and getting launchd in place.

Optionally you can package the files from the first two steps and then trigger helper.sh with a postinstall script.  This would allow for easy deployment with the method of your choice.

It installs:
- BlueSky “bluesky” unprivileged user account – we create a service user account for the proposes of running BlueSky. It is password-less so no one can log in as this user.
- /var/bluesky – this is where we put just about everything. It’s also the home folder for the BlueSky user account. The user account must own this folder.
- /Library/LaunchDaemons/com.solarwindsmsp.bluesky.plist – this daemon starts BlueSky and checks to see that it is running and connected
- /Library/LaunchDaemons/com.solarwindsmsp.bluesky.helper.plist – there are a few tasks that BlueSky needs to do with privileges. This allows those commands to execute as root.