
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install python-smbus -y
    sudo apt-get install mpd mpc -y

en in de crontab
    
    sudo crontab -e

plaats je

    @reboot sh /home/pi/Kerkradio/launcher.sh

zodat bij een reboot het programma geladen wordt.
---------------------------------------------------------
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