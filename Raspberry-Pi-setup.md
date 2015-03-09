# Setup for our Raspberry Pi for lights

Get an SD chip that is "Class 10", at least 4 Gigs.

### Image the SD chip

Download the latest [Raspbian](http://www.raspberrypi.org/downloads/) image. Extract the ".img" and [copy to your chip](http://computers.tutsplus.com/articles/how-to-flash-an-sd-card-for-raspberry-pi--mac-53600).

Slot the SD into the Rpi and boot. Plug in the ethernet cable. On the first boot, you'll be put into the raspi-config program. The options on raspi-config change a little with each new version, but generally:

* Set the keyboard layout. They've set it up as a UK keyboard which won't be right for Americans. I choose the "Generic 105-key PC", then specify the "Other" layout and then "English (US)".
* Set the locale to be "en_US UTF-8".
* Set the timezone
* Enable the ssh server. Probably under the "Advanced" menu.
* Enlarge root partition to fill SD card

Once you get to a command prompt:
```
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt-get install git vsftpd cmake libnss3 ant maven2 avahi-daemon
sudo apt-get install daemontools daemontools-run csh
sudo apt-get install x11-apps emacs epiphany-browser tightvncserver
curl -s get.pi4j.com | sudo bash
```
Now load the [Fadecandy](https://github.com/scanlime/fadecandy/releases) server:
```
wget https://github.com/scanlime/fadecandy/archive/package-02.tar.gz
tar -xf package-02.tar.gz
sudo mv fadecandy-package-02 /etc/
sudo chown -R root:root /etc/fadecandy-package-02
cd /usr/bin
sudo ln -s /etc/fadecandy-package-02/bin/fcserver-rpi fcserver
curl -o fcserver.json http://rieck.dyndns.org/stuff/linux/fcserver.json.txt
sudo cp fcserver.json /etc/
```

### Cloning and building lights_2015.jar
```
git clone https://github.com/firebears-2014/lights_2015.git
cd lights_2015
ant install
```

### Setting up a static IP address

We want to assign a [static IP address](http://www.raspberry-asterisk.org/faq/#static), so the Pi networking will work correct
even if a DHCP service isn't available.
```
cd /etc/network
sudo cp interfaces interfaces.dynamic
sudo vi interfaces
```

Change the line that says `iface eth0 inet dhcp` to 
```
iface eth0 inet static
    address 10.28.46.19
    netmask 255.0.0.0
    gateway 10.28.46.1
```

### Setting up programs to run every time we boot

We're using [DaemonTools](http://cr.yp.to/daemontools.html) to run the Fadecandy server 
on startup.  This tool will also watch our servers and restart them if they every
crash.

Add the following to /etc/init.d/rc.local:
```
csh -cf '/usr/bin/svscanboot &'
```

For each server we want to run, create a service directory and logging setup:
```
APP=fcserver
sudo mkdir -p /etc/service/${APP}
sudo mkdir -p /var/log/${APP}
sudo chmod 1755 /etc/service/${APP}
touch /etc/service/${APP}/run
```

You'll find the service setup inside the lights_2015 project directory.  Copy
all the run files over and make them executable.

*** 
Creating a backup image of the SD chip

Cloning a new copy of the SD chip from the image.
