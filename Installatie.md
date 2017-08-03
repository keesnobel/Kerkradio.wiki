# microsd kaart maken

Download de [Raspbian image](https://downloads.raspberrypi.org/raspbian_lite_latest)

Download [Etcher](https://etcher.io/) om de image op een microsd kaart te 'branden'.

Maak een leeg bestand met de naam ssh aan op de microsd kaart.

En maak een bestand wpa_supplicant.conf aan op de microsd kaart met daarin de naar jou aangepaste netwerkinstellingen.

    network={
        ssid="netwerknaam"
        proto=WPA
        key_mgmt=WPA-PSK
        psk="wachtwoord"
    }

### verbinden met rpi

download [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

open putty maak verbinding met de rpi.

1- hostname = raspberry
2- login naam = pi.
3- wachtwoord = raspberry

## Installeer benodigdheden.

    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install python-smbus -y
    sudo apt-get install mpd mpc -y

## In de crontab
    
    sudo crontab -e

plaats je

    @reboot sh /home/pi/Kerkradio/launcher.sh

zodat bij een reboot het programma geladen wordt.

## Edit /etc/mpd.conf

    sudo nano /etc/mpd.conf

verander in /etc/mpd.conf mixer type hardware naar software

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