Welcome to the **DaVinci Resolve PostgreSQL Workflow Tools** wiki!

# Development roadmap
## Context
This project started because I had previously been running disk databases for Resolve and using `rsync` in a `crontab` to back that disk database up.

Once I had more than one DaVinci Resolve Studio dongle, I [realized that I should be taking advantage of PostgreSQL databases](http://liftgammagain.com/forum/index.php?threads/resolves-cache-files-stored-on-a-nas-via-smb3-are-trashed-whenever-a-project-is-saved.9573/#post-95136), but I needed some kind of solution for automatic backup.

I quickly realized that backing up PostgreSQL databases was a wholly different task than merely backing up a few directories. Fortunately, I found [Jathavan Sriram's wonderful 2014 article that documented how to write some shell scripts](http://jathavansriram.github.io/2014/04/20/davinci-resolve-how-to-backup-optimize/) that could be used in my macOS `crontab`.

I soon realized that [`cron` had been deprecated in favor of `launchd` on macOS](https://developer.apple.com/library/content/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html#//apple_ref/doc/uid/10000172i-CH1-SW2), so I figured out how to write some simple `plist` files to load into `launchd`.

I worked out how to do this and created these templates, but I had forgotten about the `reindexdb` and `vacuumdb` commands that Jathavan Sriram had already written about.
## What's next?
This is an awkward time for this project, because although I'd love to add some additional templates for `reindexdb` and `vacuumdb` and create one unified tool for macOS's `launchd`, I'm very likely switching soon to using a CentOS 7.3 PostgreSQL server for my Resolve workstations.

At first, I thought I'd just use `cron` on this new CentOS server, but I'm probably going to try to first figure out how to port the `launchd` XML files to [`systemd` on CentOS](https://www.linux.com/learn/understanding-and-using-systemd).
## To-do list
### CentOS 7.3
1. Port the `launchd` XML file and shell script to CentOS's `systemd`
2. Add another `systemd` service and shell script for `reindexdb` and `vacuumdb` commands
3. Create a single "master" shell script to automate the creation and configuration of all `systemd` services and shell scripts for backing up _and_ optimizing the PostgreSQL databases
### macOS 10.12.6
4. Add another `launchd` XML file and shell script for the `reindexdb` and `vacuumdb` commands
5. Create a single "master" shell script to automate the creation and configuration of all `launchd` services and shell scripts for backing up _and_ optimizing the PostgreSQL databases
### macOS 10.13
6. Port the macOS 10.12.6 tools to 10.13