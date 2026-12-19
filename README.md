# Unofficial Amazon Blink Video Downloader

> **Maintained fork.** The original repository ([nayrk/Blink](https://github.com/nayrk/Blink)) is no longer maintained. This fork keeps the script working with the current Blink API.
> Latest update: December 2026 (Blink API v4). Download the latest version from [Releases](https://github.com/tpgal/Blink/releases) and report problems in this fork's [Issues](https://github.com/tpgal/Blink/issues).

I am not affiliated with the company in any way. My goal and sole purpose was to view my videos on my desktop PC and for archival purposes.

## Usage
1) Copy the code and paste it into NotePad. 

2) Modify the lines with your Blink credentials.

3) Save file as "blink.ps1" or name of your choice.

4) Right-Click saved file and "Run with Powershell".

**Location to save videos**

You do not have to modify this unless you want to save the videos to another place other than your desktop.
- $saveDirectory = "C:\Users\\$env:UserName\\Desktop"

**Your Blink Credentials**

You must modify the lines below.
- $email = "Your Email Here"

- $password = "Your Password Here"
