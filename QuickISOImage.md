**Please note! This wiki is no longer maintained. Our documentation has moved to https://securityonion.net/docs/. Please update your bookmarks. You can find the latest version of this page at: https://securityonion.net/docs/QuickISOImage.**

#### If you just want to quickly evaluate Security Onion using our ISO image: ####
  1. First, review the [Hardware Requirements](Hardware) page.
  1. Review the [Release Notes](Release-Notes) page.
  1. [Download and verify our Security Onion ISO image](https://github.com/Security-Onion-Solutions/security-onion/blob/master/Verify_ISO.md).
  1. Boot the ISO image.
  1. At the ISO boot menu, choose the default option.  
  1. Once the live desktop appears, double-click the "Install SecurityOnion" icon.
  1. Follow the prompts in the installer.  If prompted with an `encrypt home folder` or `encrypt partition` option, **DO NOT** enable this feature.  If asked about automatic updates, **DO NOT** enable automatic updates.  Reboot into your new installation.  Login using the username/password you specified during installation.
  1. Verify that you have Internet connectivity.  If necessary, configure your [proxy settings](Proxy).
  1. [Install updates and reboot.](Upgrade)  If you get any errors relating to MySQL, please see [MySQL-Upgrade-Errors](MySQL-Upgrade-Errors).
  1. Double-click the Setup icon.  The Setup wizard will walk you through configuring `/etc/network/interfaces` and will then reboot.
  1. After rebooting, log back in and start the Setup wizard again.  It will detect that you have already configured `/etc/network/interfaces` and will walk you through the rest of the configuration.  When prompted for Evaluation Mode or Production Mode, choose Evaluation Mode.
  1. Once you've completed the Setup wizard, use the Desktop icons to login to `Sguil`, `Squert`, or `Kibana`.
  1. Finally, review the [Post Installation](PostInstallation) page.