# wsl
https://docs.microsoft.com/en-us/windows/wsl/basic-commands

# How to Disable Windows File Compression
Select the “Start” button, then type “CMD“.

Right-click “Command Prompt“, then choose “Run as administrator“.

If prompted for a password, enter credentials for an account that has administrator rights.

Type the following then press “Enter“.

> fsutil behavior set disablecompression 1

You should receive a message that says “NOTE: Changes to this setting require a reboot to take effect.” Restart the computer to make the change stick.

If you wish to enable it again, you can use the command 



> fsutil behavior set disablecompression 0

# How to reduce size of docker data volume in Docker Desktop for Windows v2

Docker Desktop for Windows v2, which uses WSL2, stores all image and container files in a separate virtual volume (vhdx). This virtual hard disk file can automatically grow when it needs more space (to a certain limit). Unfortunately, if you reclaim some space, i.e. by removing unused images, vhdx doesn't shrink automatically. Luckily, you can reduce its size manually by calling this command in PowerShell (as Administrator):

> Optimize-VHD -Path $env:LOCALAPPDATA\Docker\wsl\data\ext4.vhdx -Mode Full

The docker-desktop-data vhdx is normally in this location:

> %LOCALAPPDATA%\Docker\wsl\data\ext4.vhdx

# How to install nvm
https://code-garage.fr/blog/comment-passer-facilement-dune-version-de-nodejs-a-une-autre/