Welcome to the MerusMediaPlayer wiki!

Prepare a Micro SD card with a Raspberry OS Lite image.

Mount the card on your computer before putting it into the Raspberry Pi Zero.

Allow ssh access:

     cd /Volumes/boot
     touch ssh

Create a new spa_supplicant file:

     sudo nano wpa_supplicant.conf

Enter the following information:

     country=be
     update_config=1
     ctrl_interface=/var/run/wpa_supplicant

     network={
        scan_ssid=1
        ssid="MyNetworkSSID"
        psk="Pa55w0rd1234"
     }

Use the appropriate credentials for your wifi environment.

Set up the boot config file for the Merus Amp:

     sudo nano config.txt

Switch off the on-board audio:

     dtparam=audio=off

Activate the Merus driver by adding the following line:

     dtoverlay=merus-amp

Now insert the sd card into the Raspberry Pi and boot it up.

Once booted, you should see this computer on your network and you will be able to access it through ssh:

    ssh pi@raspberrypi.local

Run the first configuration and configure as appropriate:

     sudo raspi-config

Don't forget to expand the file system and to change your password as a minimum, then reboot the RPi.

Once rebooted, log in through ssh again and check if the sound card is recognised:

     play -l

The output should look like this:

     pi@raspberrypi:~ $ aplay -l
     **** List of PLAYBACK Hardware Devices ****
     card 0: sndrpimerusamp [snd_rpi_merus_amp], device 0: Merus Audio Amp ma120x0p-amp-0 [Merus Audio Amp ma120x0p-amp-0]
       Subdevices: 1/1
       Subdevice #0: subdevice #0

Now test if the sound card is working:

     speaker-test -c2

You should hear white noise coming from both speakers. Quit though control-C.

The last step to get the Raspberry Pi ready for installing the software is to update the OS:

     sudo apt-get update
     sudo apt-get upgrade

Download and install mplayer, mpd and mpc:

     sudo apt-get install mplayer mpd mpc

We need to configure mpd:

     sudo nano /etc/mpd.conf

change the line:

     format “44100:16:2″ # optional

to:

     #format “44100:16:2″ # optional

Uncomment group and change group name:

     group “audio”

Change binding:

     bind_to_address "any"

Uncomment auto_update:

     #auto_update "yes"

Change alsa settings to:

     audio_output {
        type "alsa"
        name "My ALSA Device"
        device "hw:0,0" # optional (this gives access to the USB audio)
        # format "44100:16:2" # optional
        # mixer_device "default" # optional
        # mixer_control "PCM" # optional
        # mixer_index "0" # optional

ctrl + x and enter to save.

Now, we will restart mpd. Type:

     sudo systemctl restart mpd

Install the Java sdk appropriate for the Raspberry Pi Zero:

     sudo apt-get install openjdk-8-jdk
     
Now copy the MediaPlayer directory to the RPI, using the scp (safe copy) command:

      scp -r /local/directory pi@raspberrypi.local:/remote/directory

If your folders contain spaces, make sure to write the path between ""

Configure the MediaPlayer for auto start:

     cd
     cd mediaplayer/scripts/systemd
     sudo cp mediaplayer.service /etc/systemd/system/
     sudo cp run_systemd.sh /home/pi/mediaplayer
     cd /home/pi/mediaplayer
     sudo chmod +x run_systemd.sh
     sudo vi run_systemd.sh
     :%s/^M//g

(to enter ^M, type Ctrl-V, then Ctrl-M)

Save the file by typing:

     :wq

Edit mediaplayer.service:

     sudo nano /etc/systemd/system/mediaplayer.service

Make sure the contents looks like this:

     [Unit]
     Description=MediaPlayer
     Requires=mpd.service
     After=mpd.service
     
     [Service]
     Type=forking
     ExecStart=/home/pi/mediaplayer/run_systemd.sh
     
     [Install]
     WantedBy=multi-user.target

Ctrl-x, y, enter.

Enable the media player service:

     sudo systemctl enable mediaplayer.service

Now edit the properties. Type:

     cd ..
     sudo nano app.properties

Change the mediaplayer_friendly_name from Default to your preferred name.

Change mediaplayer_enable_avTransport from true to false.

Change web server port to 80 (not obligatory):

     web_server_port=80

Ctrl-x, y, enter.

Start the MediaPlayer service:

     sudo systemctl start mediaplayer.service

The MediaPlayer should now be visible through Linn Kazoo or other control point software.

# Roon

Alternatively, the Raspberry Pi Zero W can be configured to work with Roon. In that case the MediaPlayer is not required. However, the Roon Bridge software does not work directly with the Raspberry Pi Zero because it requires armv6. Therefore we need to set up SqueezeLite on the Pi. This way Roon can be configured to work with the Raspberry Pi. The same method will also work for older Raspberry Pi models.

## Install SqueezeLite

Here is the tutorial that worked for me: [SqueezeLite Installation](http://www.gerrelt.nl/RaspberryPi/wordpress/tutorial-installing-squeezelite-player-on-raspbian/). The below instructions are from this tutorial:

     cd
     mkdir squeezelite
     cd squeezelite
     wget -O squeezelite-armv6hf.tar.gz http://www.gerrelt.nl/RaspberryPi/squeezelite_ralph/squeezelite-armv6hf.tar.gz
     tar -zxvf squeezelite-armv6hf.tar.gz
     mv squeezelite squeezelite-armv6hf

(for newest version see: https://sourceforge.net/projects/lmsclients/files/squeezelite/linux
example url for a version directly from Ralphy sourceforge:
https://sourceforge.net/projects/lmsclients/files/squeezelite/linux/squeezelite-1.9.8.1294-armhf.tar.gz)

     sudo mv squeezelite-armv6hf /usr/bin
     sudo chmod a+x /usr/bin/squeezelite-armv6hf

List available sound cards:

     sudo /usr/bin/squeezelite-armv6hf -l

The Merus sound card should be the default.

##Starting Squeezelite at startup:

     cd /etc/systemd/system
     sudo nano seueezelite.service

Enter the following code:

     [Unit]
     Description=Squeezelite LMS player
     After=network.target
     
     [Service]
     Type=forking
     ExecStart=/etc/init.d/squeezelite start
     ExecStop=/etc/init.d/squeezelite stop
     PIDFile=/var/run/squeezelite-armv6hf.pid
     
     [Install]
     WantedBy=multi-user.target

And save (Ctrl-X).

(Instructions again by Gerrelt.nl)

     cd /home/pi/squeezelite
     sudo wget http://www.gerrelt.nl/RaspberryPi/squeezelite_settings.sh
     sudo mv squeezelite_settings.sh /usr/local/bin
     sudo chmod a+x /usr/local/bin/squeezelite_settings.sh
      
     sudo wget http://www.gerrelt.nl/RaspberryPi/squeezelitehf.sh
     sudo mv squeezelitehf.sh /etc/init.d/squeezelite
     sudo chmod a+x /etc/init.d/squeezelite
      
     sudo wget http://www.gerrelt.nl/RaspberryPi/squeezelite.service
     sudo mv squeezelite.service /etc/systemd/system
     sudo systemctl enable squeezelite.service 
     cd /home/pi

Now change the settings for Squeezelite and make it work with the Merus card:

     sudo nano /usr/local/bin/squeezelite_settings.sh

Look for the line that starts with SL_SOUNDCARD and amend it to look like this:

     SL_SOUNDCARD="sysdefault:CARD=sndrpimerusamp"

Look for the line that starts with SL_NAME and amend it to look like this:

     SL_NAME="MyRoom"

Change the name to whatever takes your fancy.

## Add AirPlay through Shairport

(From [Infineon Merus HAT](https://www.infineon.com/dgdl/Infineon-KIT_40W_AMP_HAT_ZW-UserManual-v01_00-EN.pdf?fileId=5546d4626eab8fbf016eef8084096be6))

     cd
     sudo apt-get install shairport-sync

The Raspberry Pi host name as set through raspi-config will be advertised as an AirPlay target.



