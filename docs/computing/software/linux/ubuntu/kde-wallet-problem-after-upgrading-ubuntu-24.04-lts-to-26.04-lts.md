# KDE Wallet problem after upgrading Ubuntu 24.04 LTS to 26.04 LTS

My wallet became inaccessible with Wallet settings and KWalletManager after
upgrading Ubuntu 24.04 to 26.04. Both settings section and KWalletManager
went blank on any operations

Checking on user journal:
```bash
$ journalctl --user -r
...
org.kde.kwalletd6[5762]: qt.qpa.services: Failed to register with host portal QDBusError("org.freedesktop.portal.Error.Failed", "Could not register app ID: App info not found for 'org.kde.kwalletd'")
org.kde.kwalletd6[5762]: kf.wallet.kwalletd: "Could not connect to Secret Service"
org.kde.kwalletd6[5762]: kf.wallet.kwalletd: "createDLGroup failed: maybe libqca-ossl is missing"
org.kde.kwalletd6[5762]: kf.wallet.kwalletd: "Could not connect to Secret Service"
org.kde.kwalletd6[5762]: kf.wallet.kwalletd: "createDLGroup failed: maybe libqca-ossl is missing"
...
```

Install `libqca-qt6-plugins` and reboot to fix this:
```bash
$ sudo apt install libqca-qt6-plugins
$ sudo reboot
```
