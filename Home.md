This is a fork of the original [ruTorrent plugin](https://code.google.com/p/rutorrent/wiki/PluginAutodlirssi) for [autodl-irssi](http://sourceforge.net/projects/autodl-irssi/) with the goal to keep up with the needs of the community.

## Installation

Navigate to the ruTorrent plugin directory. If using the official version of the ruTorrent plugin, remove the autodl-irssi directory found there.

```text
sudo git clone https://github.com/autodl-community/autodl-rutorrent.git autodl-irssi
sudo cp autodl-irssi/_conf.php autodl-irssi/conf.php
sudo chown -R www-data:www-data autodl-irssi
```

This install assumes ruTorrent is not password protected. For password protected (i.e., multi-user) setup, you need to copy conf.php to the user plugins directory and not to the plugin directory. Eg. you need to copy it to a path similar to /var/www/rutorrent/conf/users/YOUR-USER-NAME/plugins/autodl-irssi.

For users without root access that can customize ruTorrent (some shared seedboxes), navigate to your ruTorrent plugin directory.

```text
git clone https://github.com/autodl-community/autodl-rutorrent.git autodl-irssi
cp cp autodl-irssi/_conf.php autodl-irssi/conf.php
```

Now edit conf.php to include your gui-server port and password from config. It should look similar to:

```
<?php
$autodlPort = 12345;
$autodlPassword = "secretpass";
?>
```