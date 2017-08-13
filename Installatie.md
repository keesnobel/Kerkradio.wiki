# microsd kaart maken

Download de [Raspbian image](https://downloads.raspberrypi.org/raspbian_lite_latest)

Download [Etcher](https://etcher.io/) om de image op een microsd kaart te 'branden'.

Maak een leeg bestand met de naam ssh aan op de microsd kaart.

En maak een bestand wpa_supplicant.conf aan op de microsd kaart met daarin de naar jou aangepaste netwerkinstellingen.

    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1
    network={
        ssid="netwerknaam"
        psk="wachtwoord"
    }

### verbinden met rpi
wacht een aantal minuten als je voor het eerst de pi boot.

download [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) op de pc

open putty maak verbinding met de rpi.

hostname = raspberrypi  
login naam = pi  
wachtwoord = raspberry  

# setup in de rpi.
    sudo raspi-config
verander je wachtwoord.  
en zet onder 'interfacing options' i2c aan.  

## Installeer benodigdheden.

    sudo apt-get update && sudo apt-get upgrade -y
    sudo apt-get install python-smbus -y
    sudo apt-get install mpd mpc -y
    sudo apt-get install git -y
    sudo apt-get install build-essential python-dev python-pip -y
    sudo pip install psutil

### clone het programma van git
    git clone https://github.com/keesnobel/Kerkradio.git

### bestanden uitvoerbaar maken

    chmod +x Kerkradio/launcher.sh
    chmod +x Kerkradio/kerkradio.py

### In de crontab (kies nano -- optie 2)
### maar opstarten via [[systemd|systemd]] is beter
    
    crontab -e

plaats je

    @reboot sh /home/pi/Kerkradio/launcher.sh

zodat bij een reboot het programma geladen wordt.

### Edit /etc/mpd.conf

    sudo nano /etc/mpd.conf

### verander in /etc/mpd.conf mixer_type "hardware" naar software

	# An example of an ALSA output:
	#
	audio_output {
	        type            "alsa"
	        name            "My ALSA Device"
	#       device          "hw:0,0"        # optional
	        mixer_type      "software"      # optional
	#       mixer_device    "default"       # optional
	#       mixer_control   "PCM"           # optional
	#       mixer_index     "0"             # optional
	}
	#

## reboot
    sudo reboot

### zet mixer op juiste volume.
     amixer cset numid=1 95%

# systemd[systemd]
    sudo nano /lib/systemd/system/kerkradio.service  

### zet de volgende text daarin

    [Unit]
    Description=kerkradio Service
    After=multi-user.target

    [Service]
    Type=idle
    ExecStart=/usr/bin/python /home/pi/Kerkradio/kerkradio.py > /home/pi/kerkradio.log 2>&1

    [Install]
    WantedBy=multi-user.target  

### permissies
    sudo chmod 644 /lib/systemd/system/kerkradio.service

### configure systemd
    sudo systemctl daemon-reload  
    sudo systemctl enable kerkradio.service  
    sudo reboot  
### check
    sudo systemctl status kerkradio.service