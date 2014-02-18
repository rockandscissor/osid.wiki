Currently these instructions are un-tested but will be updated when time permits, if you would like to provide feedback or amends to these instructions please contact us through Github:

1. Write latest Raspbian to a suitably sized memory card.
2. Run `raspi-config` and set the following options: 
   a) hostname set to `osid`
   b) expand the file system to fit memory card
   c) change graphic memory to `16Mb` to maximise available memory to the processor.
3. Run `sudo apt-get update` and `sudo apt-get upgrade —show-upgraded`
4. Run `sudo apt-get install apache2`
5. Modify the Apache2 default configuration to point to `/etc/osid/www/public_html` directory (I think you need to edit `/etc/apache2/sites-available/default` and change the `DocumentRoot` setting to match the osid public_html path). Make sure to run `sudo /etc/init.d/apache2 reload` to ensure changes are applied.
6. Next run `sudo apt-get install php5 php-pear` to install PHP.
7. Restart Apache2 using sudo `/etc/init.d/apache2 restart`
8. You will also need to install the `dcfldd` package using `sudo apt-get install dcvldd`
9. Copy the files contained in this project to the path `/etc/osid`
10. Add a cron job to the root crontab by typing `crontab -e` and then putting in this rule: `* * * * * /etc/osid/system/write.sh`
11. You will also need to install the samba package using `sudo apt-get install samba` (you will save images to be written to the Pi at `\\osid.local\Images` (Windows) or `smb://osid.local/Images` (Mac/Linux)
Make sure your `/etc/samba/smb.conf` matches the configuration below and once this is done restart the raspberry pi and you should be good to go:
`[global]`

`workgroup = WORKGROUP`

`server string = Open Source Image Duplicator`

`map to guest = Bad User`
`security = user`

`log file = /var/log/samba/%m.log`
`max log size = 50`

`interfaces = lo eth0`
`guest account = http`

`dns proxy = no`

`[Images]`
`path = /etc/osid/imgroot`
`public = yes`
`only guest = yes`
`writable = yes`
12. Your done! Visit http://osid.local in your web browser to get started!