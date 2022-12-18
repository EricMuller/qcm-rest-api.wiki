# wsl
https://docs.microsoft.com/en-us/windows/wsl/basic-commands

# How to Disable Windows File Compression
Select the “Start” button, then type “CMD“.

Right-click “Command Prompt“, then choose “Run as administrator“.

If prompted for a password, enter credentials for an account that has administrator rights.

Type the following then press “Enter“.

fsutil behavior set disablecompression 1

You should receive a message that says “NOTE: Changes to this setting require a reboot to take effect.” Restart the computer to make the change stick.

If you wish to enable it again, you can use the command fsutil behavior set disablecompression 0