# How to Install Git
## Base Git Install
### Windows

There are lots of mirrors with installers for different versions of git, the here is a link to the one from [git-scm](https://git-scm.com/download/win). Upon opening the link the most recent version of the git installer should automatically begin downloading itself onto your machine. If not then simply click the link that corresponds to your OS.

Once the git installer has been downloaded launch the install wizard. This install may be slightly different to the ones you are used to that pretty much just sort themselves out, instead it will present you with a lot of configuration options that can seem slightly overwhelming at first. But do not worry, the default options are a majority of the install are the ones you are going to want to stick with.

This guide will not go into details about every options window that is presented, but rather just look at the options you may want to change when progress through the install. Therefore, if an option window opens that is not mentioned here then unless you see something on it you wish to change just move through it without modifying the default options.  

The first option that may require modification is the git default editor. The default option usually presented for this is Vim. A couple of editors that you may find much more intuitive are [Notepad++](https://notepad-plus-plus.org/) and [Atom](https://atom.io/). It is at the end of the day up to your personal preference and there is no one correct answer.

The next option that you may consider altering is adjusting your windows PATH. If you are unsure what this means then it is highly suggested that you leave it on the default option that attaches a minimal git wrapper to your PATH. If you do manage your own PATH however, it is suggested that select to only use git from the git bash and just add it yourself later.

Finally, when configuring the extra options it is suggested that file system caching and the git credentials manager are enabled.

Once these options have been configured and the install wizard has done its magic you should be able to access git from your cmd.

### Mac

A majority of Mac OS' come prepackage with git that can be accessed through the terminal. You can check that git is installed and what version by entering

`git --version` 

## Git GUI

Git can be very cumbersome and confusing to use through the command line. It is therefore suggested that you use a GUI to interface with it. The one suggested is [GitKraken](https://www.gitkraken.com/), a great tool for simplifying your interactions with git and visualising workflows. You DO NOT need to have git installed for GitKraken to work, by running its installer it will also install git for you. 