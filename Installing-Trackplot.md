I ultimately used [Trackplot](https://github.com/PoisonAlien/trackplot) to visualize ATAC-Seq peaks for Jordan's project. While installing the program on R is fairly straightforward, there are some hiccups you will likely encounter during set-up.

## 1. Installing Trackplot (R).

Trackplot itself is a fairly simple install. Using either `devtools` or `remotes`, use the `install_github()` command to obtain it as a package:

```
remotes::install_github(repo = "poisonalien/trackplot")
```

If you try to run it now, however, it will fail - there are command-line dependencies it needs to run. This documentation will attempt to go through these dependencies so that you have no surprises when running the command.

## 2. Installing bwtool

This is a command line tool used to process BigWig files. The GitHub page for trackplot includes a pre-built binary at the bottom of the page, and I would strongly recommend using that. However, my Mac would not let me run it initially. If that happens, go to System Settings, go to Privacy and Security, and scroll to where it allows you to select between "App Store Only" and "App Store and identified developers." Instead of selecting between these two options, find where it identified you trying to run a program it didn't recognize. Allow it to run bwtools. While you will get a pop-up the next time you run it, it will allow you to run it from this point forward.

## 3. Installing mysql

The documentation for Trackplot does not mention this, but I ran into this myself, so I will discuss it. This is another command line program that needs to be installed for trackplot to run. If you are on Mac, install it with `brew`:

```
brew install mysql
```

If brew is unavailable to you, install it with the following commands. Make sure you know the password to your Mac, and then follow the commands at the end of installation to make brew executable:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```