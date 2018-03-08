raspi-config
	Locale german....
	Tastatur German
	Audio force auf 3,5mm jack
	Expand Filesystem
	Passwort ändern
sudo apt-get update
sudo apt-get upgrade
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y git libttspico* nginx nodejs espeak libasound2-dev omxplayer
sync
sudo adduser timo
	Passwort: omit
	Name: Timo
	Zimmernummer: Device
	Telefon: []
sudo adduser timo sudo
usermod -a -G video timo
usermod -a -G audio timo
sudo nano /etc/rc.local
	Add chmod 777 /dev/ttyUSB0
su - timo
sudo mkdir /opt/timo
sudo mkdir /var/timo
sudo mkdir /var/log/timo
sudo chown timo:timo timo
sudo chown timo:timo /var/log/timo
sudo chown timo:timo /var/timo
echo "[]" >  /var/timo/database.json
sudo npm install -g pm2 node-gyp
pm2
pm2 list
sudo env PATH=$PATH:/usr/bin /usr/lib/node_modules/pm2/bin/pm2 startup systemd -u timo --hp /home/timo
cd /opt/timo
git clone https://github.com/teamtimo/timo-data
cd timo-data
npm install
nano config.json
	Pfad für dbfilelocation anpassen /var/timo/database.json
pm2 start app.js --name="50210_timo-data"
cd ..
git clone https://github.com/teamtimo/timo-io
cd timo-io
npm install
nano config.json
	 Pfad für serialport anpassen /dev/ttyUSB0
pm2 start app.js --name="50218_timo-io"
cd ..
git clone https://github.com/teamtimo/timo-player
cd timo-player
 npm install
nano config.json
	=> Pfade für services anpassen:
		"ioservice":"http://localhost:50218", 
		"dataservice":"http://localhost:50210",
 pm2 start app.js --name="50215_timo-player"
pm2 save