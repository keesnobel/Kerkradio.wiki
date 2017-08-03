    git clone https://github.com/keesnobel/WiFi_Check.git
    sudo cp WiFi_Check/WiFi_Check /usr/local/bin
    sudo chmod 0755 /usr/local/bin/WiFi_Check
    crontab -e

en voeg regel toe aan crontab   

    */1 * * * * sudo /usr/local/bin/WiFi_Check