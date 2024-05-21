> [!WARNING]  
> Currently this guide is mainly for Linux and if following using Windows, some installation methods will be different.

# Introduction
This guide will cover the basics of setting up Lucid for your own personal use. If your following the guide using Windows, the installation methods for Node, FFMPEG, might be different and is currently not covered in detail, other than that the rest of the sections will be follow-able no matter the OS. This guide will also NOT cover how to change in-depth parts of the bot or add things to the bot (ex. commands, support for multiple servers, etc).

## Node
First this bot runs on Node, therefore we need to install it and its requirements first.

Before installing node lets check if node is already installed, if the output shows a node version then you can proceed to the end of the node section to update and use the proper node version for the bot to work properly.
```
# Check current node version
node -v
```

[Node Setup](https://nodejs.org/en/download/package-manager) is a perfect way to install these requirements for Linux, Windows, or MacOS.

> [!WARNING]  
> Lucid and its dependencies require a Node version of 18.17 or higher.

If you accidentally install the wrong node version you can easily correct it by (replace NVM with FNM if using FNM)
```
# Install correct node version, can be 18.17.0 or higher
nvm install 18.17.0
# Set nvm to use the correct node version (replace 18.17.0 with the version you installed if different)
nvm use 18.17.0
```
## FFMPEG
Second installing FFMPEG is pretty straightforward

WIP
## Bot Files
Third, now that we have Node and its correct version installed, we now can grab the lucid files from the [github](https://github.com/josephdorman/lucid). You can either just download the respository as a ZIP file and then extract the files, or if you intend to do version control and edit/change or add to the bot you can run
```
# Clone the repository
ssh clone git@github.com:josephdorman/lucid.git
```
And with that you should now have the bot files on your own system.
