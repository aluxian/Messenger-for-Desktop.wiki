# Facebook Messenger For Desktop

This wiki aims to regroup information about the Messenger For Desktop software that might be useful for the users, testers and developers. Feel free to ask us about missing informations.

[![Join the chat at gitter.im/Aluxian/Facebook-Messenger-Desktop](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/Aluxian/Facebook-Messenger-Desktop?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)

## QA

- **Is the software still maintained?**

    YES! We have now have new officials maintainers:
    - [Sytten](https://github.com/sytten)
    - [Nevercast](https://github.com/nevercast)

- **What is the current stable version?**

    The current stable version is [v1.4.3](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.4.3) released in June 2015. We are trying slowly to move it to [v1.4.8](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.4.8) which has many bug fixes and is based on [Sytten's fork](https://github.com/Sytten/Facebook-Messenger-Desktop).

- **What are the other versions?**

    The framework ([NW.JS](https://github.com/nwjs/nw.js)) we use in [v1.4.3](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.4.3) and [v1.4.8](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.4.8) has not been updated for a long time. The [v1.5.0-beta.0](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.5.0-beta.0) is a release in which we updated it. Many changes occurred with the upgrade, but we encourage you to test it. 

- **The software won't open, what do I do?**

    1- Try to delete the cache/config folder. The location of the cache is different on each operating system.
    - Linux: ~/.config/Messenger
    - Windows: Appdata/local/Messenger
    - Mac: *To be determined*

    2- Try reinstalling the software (always delete the cache/config folder).

    3- Try launching the application with administrator/sudo rights.

    When launching the software from a command line, you will be able to see the errors and report them to us. Please read below to see if the error is known before opening a new issue.

- **I have SSL errors, what is wrong?**

    We do know that SSL errors sometime occur with the stable [v1.4.3](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.4.3) and with the new [v1.4.8](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.4.8). This is due to a bug in a library used by the old version of NW.JS used in the software. The fix is simply to use the [v1.5.0-beta.0](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.5.0-beta.0) which as an updated version of NW.JS.

- **How can I uninstall the software completely**

    - Windows: Run the uninstaller located in the software directory (*Program Files*). Please be sure to close the software before you proceed.
    - Linux: If you installed the software using a package manager (deb or rpm), use it to remove the software.
    - Mac: Just delete the application as usual on OSX.

    **Please note**: for [v1.4.3](https://github.com/Aluxian/Facebook-Messenger-Desktop/releases/tag/v1.4.3) and below, you must also manually delete the cache folder (see *The software won't open, what do I do?*).
