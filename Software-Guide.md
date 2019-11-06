# Using Installer
You can use the installer to facilitate some small stuff.
* Make sure you put everything in `/home/pi/todaymemebot/`. So `driver.py`, `installer.sh`, and `links.txt`are there.
* Make sure the permissions of the `installer.sh` file is 755 or -rwxr-xr-x:
```
chmod +x /home/pi/todaymemebot/installer.sh
```
* Edit `API Key`, `API Secret`, `Access Token`, and `Access Token Secret` inside `driver.py` and put your own from twitter's developer account
* Now you're ready to run the `installer.sh` file:
```
cd /home/pi/todaymemebot/
sudo ./todaymemebot
```
*The installer will add a cron job to root that runs the script everyday at 12:00PM. You can modify the time using the following command:
```
sudo crontab -e
```
# Manual Configuration
* First of all you need to add the `tweepy` package to python using:
```
sudo pip3 install tweepy
```
* Then we need to run the script `driver.py` every day at 12:00PM. In order to do so run:
```
sudo crontab -e
```
* The paste the following line at the end of the opened file:
```
0 12 * * * /usr/bin/python3 /home/pi/todaymemebot/driver.py > /home/pi/todaymemebot/log
```