# Ultimate Torrent Setup

## Introduction

### Assumptions
This guide will help you setup the ultimate automatic torrent downloading solution. You will setup and configure, on Ubuntu server 14.04, rtorrent+rutorrent, Sickbeard, CouchPotato and Apache as a web proxy for all these. This guide assumes that you would like to be able to access all these interfaces from anywhere on the Internet (using a login form secured with an SSL certificate) and that you have a domain name you will use. This guide includes making a self-signed certificate if you don't have or don't want to purchase an SSL cert. Just keep in mind that you will get a certificate warning until you add a permanent exception in your browser.

### How it Works
We will be using the ruTorrent plugins autotools, ratio & extratio to accomplish what we want. The way these plugins work is best described by an example:  
Say you have a directory /torrent for your torrent downloads. What you would do is create three sub dirs in that directory called watch, download and complete. Inside these directories will contain a mirrored directory structure for the different categories of torrents you download. So your structure might look like this:  
[[images/directories.png]]  
So if you drop a torrent into /torrent/watch/tv/sickbeard, the torrent download is started in /torrent/download/tv/sickbeard. Also a label is automatically applied to the torrent based on the directory: in this example our torrent would receive the label tv/sickbeard. Once the torrent is finished downloading, a hard link will be created in /torrent/complete/tv/sickbeard. A hard link means that a duplicate file is made, but it shares the same data as the original. This is beter than copying because it is instant and you don't have to duplicate the data on your hard drive. So now if we just have Sickbeard watch the /torrent/complete/tv/sickbeard directory it can process the hard linked files and move them to a final TV directory, AND we can continue to seed with the original file in /torrent/download/tv/sickbeard with no problems. Even when we delete the file in the download directory, it won't affect the other hard link in the place where Sickbeard placed it.  
We'll also create some Ratio Rules that will seed a torrent of a specific label to a specified ratio and then automatically delete the torrent. So you won't have to monitor your torrents and manually clean them up when they've seeded enough, they will automatically seed to the perfect amount and then delete themselves.  
The end result will be: you add a show to Sickbeard, Sickbeard will automatically search for new episodes and download the torrent file as soon as it's available. The torrent will be added and started in rtorrent. As soon as the download is complete, Sickbeard will process the hard link of the data by renaming it nicely, downloading the metadata and art and placing it in a nice, organized TV Shows folder. Meanwhile rtorrent will still be seeding the original file until it reaches the defined ratio, and then will auto delete the torrent and the original file from the download dir.  100% automated TV downloading! Couchpotato does the same thing for movies.

## Install rtorrent, rutorrent, Sickbeard, CouchPotato

Login as your user and make sure your Ubuntu server is all up to date. Then execute these commands one line at a time.

Install Prereqs
```
sudo apt-get update

sudo apt-get install -y git-core subversion build-essential automake libtool libcppunit-dev libcurl4-openssl-dev libsigc++-2.0-dev libncurses5-dev zip rar unrar apache2 apache2-utils php5 php5-curl php5-geoip python-cheetah mediainfo libav-tools

```

Download the configs repo, which contain the necessary config files you will need.
```
cd ~

git clone https://github.com/xombiemp/ultimate-torrent-setup.git configs

```

### rTorrent

#### Install xmlrpc from svn
```
cd /usr/local/src

sudo svn checkout http://svn.code.sf.net/p/xmlrpc-c/code/advanced xmlrpc-c

cd xmlrpc-c

sudo ./configure

sudo make

sudo make install

```

#### Install libtorrent
```
cd /usr/local/src

sudo wget http://libtorrent.rakshasa.no/downloads/libtorrent-0.13.4.tar.gz

sudo tar xzfv libtorrent-0.13.4.tar.gz

cd libtorrent-0.13.4

sudo ./configure

sudo make

sudo make install

```

#### Install rtorrent
```
cd /usr/local/src

sudo wget http://libtorrent.rakshasa.no/downloads/rtorrent-0.9.4.tar.gz

sudo tar xzfv rtorrent-0.9.4.tar.gz

cd rtorrent-0.9.4

sudo ./configure --with-xmlrpc-c

sudo make

sudo make install

```

#### Make Directories
Create the session directory for rtorrent
```
mkdir -p ~/.config/rtorrent/session

```

Create and change directory to where you are going to download all your torrents to. For this guide we are using /data.
```
sudo mkdir /data

cd /data

```

Then execute this command which will create the folder structure I illustrated earlier:
```
sudo mkdir -p torrent/{complete/{movie/couchpotato,music,tv/sickbeard,game,book,software,other},download/{movie/couchpotato,music,tv/sickbeard,game,book,software,other},watch/{movie/couchpotato,music,tv/sickbeard,game,book,software,other}} Media/{Movies,'TV Shows'}

```

Give these folders full permissions by executing this on the parent directory:
```
sudo chmod -R 777 /data

```

or whatever your path is.

#### Make Config Files and Boot Script

Make rtorrent config file:
```
cd ~

mv ~/configs/rtorrent.rc ~/.config/rtorrent/

```

Edit *~/.config/rtorrent/rtorrent.rc* and look for where it says 

>/CHANGE/THIS/PATH 

for the directory path and edit the path for your setup. In our example, the directory path is the download directory we created previously, /data/torrent/download.
Look for 

>CHANGETOUSER 

in the session path and the path for the rtorrentToSickBeard.py script and change it to your username.  
Also look for 

>APACHE_WEBAUTH_USER 

at the bottom and change it to the user that you want to use for Apache web authentication (we haven't created the login yet but we will later). Change any other random options that you want.

```
sudo mv ~/configs/rtorrent /etc/init.d/

sudo chmod +x /etc/init.d/rtorrent

sudo update-rc.d rtorrent defaults

```

Edit */etc/init.d/rtorrent* and change the following to your user:

>USERNAME="YOURUSER"

### ruTorrent

#### Install ruTorrent
The script update-rutorrent will install rutorrent and any plugins you want automatically. Then whenever you run it again it will update rutorrent and any plugins that have updates.
```
sudo mv ~/configs/update-rutorrent /usr/local/bin/

sudo chmod +x /usr/local/bin/update-rutorrent

```

Edit */usr/local/bin/update-rutorrent* and change the webroot_path if it is different for you (probably not).
Edit the plugins variable to include or exclude any plugins that you want. You can leave it as it is to use the plugins that I use. The ones you have to keep are autotools, ratio, extratio and throttle.
Once all the edits are made to the script, run it to install rutorrent and your plugins:

```
sudo update-rutorrent

```

#### Edit ruTorrent configs
Edit */var/www/rutorrent/conf/config.php*
Change $topDirectory to the top directory where your torrents are downloaded. In our example:

>$topDirectory = '/data/';

Change:

>$saveUploadedTorrents = false;

Edit */var/www/rutorrent/plugins/autotools/conf.php*
The $autowatch_interval variable is how often in seconds it looks in the watch folders for new torrent files. I changed mine to:

>$autowatch_interval = 5;

Edit */var/www/rutorrent/plugins/fileshare/conf.php*
Set the $downloadpath variable to match the domain you will use to access your site:

>$downloadpath = 'http://yourdomain.com/public/share.php';

Edit */var/www/rutorrent/plugins/screenshots/conf.php*
Set the following variable value:

>$pathToExternals['ffmpeg'] = '/usr/bin/avconv';

#### Configure Apache

###### Make Apache config file
```
sudo mv ~/configs/apache-portal.conf /etc/apache2/sites-available/

sudo a2dissite 000-default.conf

sudo a2ensite apache-portal.conf

```

Edit */etc/apache2/sites-available/apache-portal.conf* and find all four instances of

>SessionCryptoPassphrase CHANGEME

and change CHANGEME to the same unique passphrase.

###### Enable necessary modules
```
sudo a2enmod rewrite request headers proxy_http auth_form session_cookie session_crypto ssl

```

###### Setup default site files
```
sudo mv ~/configs/site/* /var/www/

sudo mkdir /var/www/public

sudo ln -s /var/www/rutorrent/plugins/fileshare/share.php /var/www/public/

sudo chown -R www-data:www-data /var/www/*

```

###### Create password for Apache authentication
```
sudo htpasswd -c /etc/apache2/passwd APACHE_WEBAUTH_USER

```

Replace APACHE_WEBAUTH_USER in the command with the same username as you put in the bottom of rtorrent.rc.

###### Create self-signed SSL cert (you can skip this step if you are using a purchased cert)

Edit */etc/ssl/openssl.cnf* and uncomment the line that says:

>req_extensions = v3_req # The extensions to add to a certificate request

Go the v3_req section and add subjectAltName variable at the bottom so it looks like

>[ v3_req ]
>
>\# Extensions to add to a certificate request
>
>basicConstraints = CA:FALSE  
>keyUsage = nonRepudiation, digitalSignature, keyEncipherment  
>subjectAltName = @alt_names

Under that section add another section that lists your domain name so it looks like

>[ alt_names ]  
>DNS.1 = yourdomain.com  
>DNS.2 = *.yourdomain.com

Now generate your certificate:
```
sudo openssl req -new -newkey rsa:2048 -x509 -extensions v3_req -days 36500 -nodes -out /etc/apache2/ssl.pem -keyout /etc/apache2/ssl.pem

```

You’ll now have to fill out some info about your certificate.  This is an example:

>Country Name (2 letter code) [AU]:US  
>State or Province Name (full name) [Some-State]:California  
>Locality Name (eg, city) []:Los Angeles  
>Organization Name (eg, company) [Internet Widgits Pty Ltd]:FakeName  
>Organizational Unit Name (eg, section) []:IT  
>Common Name (e.g. server FQDN or YOUR name) []:FakeName  
>Email Address []:  

###### Configure some Apache and PHP default values
Edit */etc/apache2/apache2.conf* and add the directive for your server’s hostname:

>ServerName “hostname”

Edit */etc/php5/apache2/php.ini* and search for the line that contains date.timezone =.  Set the value for your timezone from <a href="http://www.php.net/timezones" target="_blank">PHP Timezones</a>. Mine looks like:

>date.timezone = America/Denver

Edit */etc/php5/cli/php.ini* and do the same thing as above.

### Sickbeard

#### Install Sickbeard, Bootscripts and Configure
I've always used the main Sickbeard repository and never had any problems. Other people have found success with one of the many Sickbeard forks on github. Any of the forks should would just fine with this guide and all you should need to change is the repository url in the git clone command. Here are a couple that people have recommended:  
<a href="https://github.com/junalmeida/Sick-Beard.git" target="_blank">https://github.com/junalmeida/Sick-Beard.git</a>  
<a href="https://github.com/SiCKRAGETV/SickRage.git" target="_blank">https://github.com/SiCKRAGETV/SickRage.git</a>
```
cd ~

git clone https://github.com/midgetspy/Sick-Beard.git .sickbeard

sudo cp ~/.sickbeard/init.ubuntu /etc/init.d/sickbeard

sudo chmod +x /etc/init.d/sickbeard

sudo update-rc.d sickbeard defaults

mkdir ~/.config/sickbeard

sudo mv ~/configs/sickbeard /etc/default/

mv ~/configs/rtorrentToSickBeard.py ~/.sickbeard/autoProcessTV/

chmod +x ~/.sickbeard/autoProcessTV/rtorrentToSickBeard.py

mv ~/.sickbeard/autoProcessTV/autoProcessTV.cfg.sample ~/.sickbeard/autoProcessTV/autoProcessTV.cfg

```

Edit */etc/default/sickbeard* and change the following to your user name:

>SB_USER=YOURUSER

Edit *~/.sickbeard/autoProcessTV/autoProcessTV.cfg* and set

>web_root=/sickbeard

### CouchPotato

#### Install CouchPotato, Bootscripts and Configure

```
cd ~

git clone https://github.com/RuudBurger/CouchPotatoServer.git .couchpotato

sudo cp ~/.couchpotato/init/ubuntu /etc/init.d/couchpotato

sudo chmod +x /etc/init.d/couchpotato

sudo update-rc.d couchpotato defaults

mkdir ~/.config/couchpotato

sudo mv ~/configs/couchpotato /etc/default/

sudo rm -r ~/configs/

```

Edit */etc/default/couchpotato* and change the following to your user name:

>CP_USER=YOURUSER 

### Finish up

```
sudo ldconfig

sudo service apache2 restart

sudo service rtorrent start

sudo service sickbeard start

sudo service couchpotato start

sudo service sickbeard stop

sudo service couchpotato stop

```

Edit *~/.config/sickbeard/config.ini* and change:

>web_root = /sickbeard

Edit *~/.config/couchpotato/settings.conf* and change:

>url_base = /couchpotato

```
sudo service sickbeard start

sudo service couchpotato start

```

## Configure the GUI Settings

### rutorrent
First browse to https://yourdomain.com/rutorrent  
You will be presented with the login window:  
[[images/rutorrent/Login.png]]  
Login with the username and password you created earlier.

Click on the gear cog to enter the settings.  
In Autotools enable all the options and browse to your complete and watch directories. Also, be sure to select Hard Link for the operation type:  
[[images/rutorrent/Autotools.png]]

In History I only check Deletion. This is nice because sickbeard could download a torrent, seed it to 2.0, and delete it all while you are sleeping. So the History plugin will let you see a record of when it was deleted and what your ratio was, just for your sanity:  
[[images/rutorrent/History.png]]

In Ratio Groups set up a default group and a sickbeard group:  
[[images/rutorrent/RatioGroups.png]]

Click ok. Then click on the wrench/screwdriver next to the gear cog and click on Ratio Rules. Set up a rule for sickbeard:  
[[images/rutorrent/RatioRules.png]]  
You can setup another Ratio Rule for Couchpotato downloads too, if you want.

Now when you add a torrent you just click on the directory button and choose which category it is. Then it will automatically receive that label and it will download to the proper directory.  
[[images/rutorrent/AddTorrent.png]]

### Sickbeard
Now browse to https://yourdomain.com/sickbeard  
Click on the Config tab and click General  
[[images/sickbeard/General.png]]  
Uncheck Launch Browser. Be sure to click on Save Changes between each page.

Click on Search Settings  
[[images/sickbeard/Search.png]]  
You can change the search frequency to a different interval if you want. Check Search Torrents and browse to your watch dir.

Click on Search Providers  
[[images/sickbeard/Providers.png]]  
Check your desired providers. Configure the provider with the info it asks for, which you will usually find in your respective rss feed url for the tracker.

Click on Post Processing  
[[images/sickbeard/Post-Processing.png]]  
Browse to your complete sickbeard directory and then match my checkbox configuration.

[[images/sickbeard/Naming.png]]  
Match my naming settings. This is my custom patern: 
```
Season %0S/%SN - s%0Se%0E - %EN
```

[[images/sickbeard/Metadata.png]]  
Select the XBMC 12+ metadata and check all the boxes you want.

Click on Home -> Add Shows -> Add New Show  
Click on Step 2, under Pick the parent folder click the New button  
[[images/sickbeard/ParentFolder.png]]  
Browse to your TV Shows directory. Finally, click Set as Default button.

Click on Step 3  
[[images/sickbeard/DefaultOptions.png]]  
Change the prefered quality to what you want, and click Save Defaults.

### CouchPotato
Now browse to https://yourdomain.com/couchpotato  
You'll see a Wizard when you first login. Just click the Finish button; we'll configure the settings manually.

Click the gear cog and click settings.

[[images/couchpotato/General-cp.png]]  
Uncheck Launch the browser when I start.

Click on Searcher, check the box for Advanced Settings  
[[images/couchpotato/Searcher.png]]  
Change the search frequency if you want.

[[images/couchpotato/Providers-cp.png]]  
Configure your providers.

Click Categories  
[[images/couchpotato/Categories.png]]  
You can create a category like the above that requires the source to be Blu-Ray. 
```
bluray, blu-ray, blu & ray
```

Click on Qualities  
[[images/couchpotato/Sizes.png]]  
I've found that these sizes work well. I've missed some downloads when I used the default values.

Click Downloaders  
[[images/couchpotato/Downloaders.png]]  
Click Black hole and browse to your watch couchpotato directory.

Click Renamer and match my settings  
[[images/couchpotato/Renamer.png]]

Click Metadata and match my settings  
[[images/couchpotato/Metadata-cp.png]]

## Conclusion
Now that everything is configured you can add TV shows to Sickbead and movies to Couchpotato and watch the magic. Sickbeard and CouchPotato will notify you in their interface when they have updates available.  You can keep rutorrent up to date by running the update-rutorrent script again. If rtorrent releases an update that you want to install, just follow the install sections of this guide again with the new files for xmlrpc, libtorrent and rtorrent.

Enjoy 100% automated TV and movie downloading!

## Optional Extras
These are some additional things you can do that make this setup even better.

### Notifications
Both Sickbeard and CouchPotato have the ability to notify you when they start a download and finish a download. My favorite provider, and the one I use, is <a href="https://pushover.net" target="_blank">Pushover</a>. Pushover supports both iOS and Android and is simply a one time purchase rather than a monthly subscription.
#### Sickbeard
Click Config -> Notifications. Check Pushover (or your provider of choice) and configure the settings.  
[[images/sickbeard/Notifications.png]]
#### CouchPotato
Click the gear cog -> Settings -> Notifications. Check Pushover (or your provider of choice) and configure the settings.  
[[images/couchpotato/Notifications.png]]

Now you will receive a notification when ever a show or movie starts and finishes downloading.  
[[images/pushover.png]]

### Mobile Access
Now that everything is setup, you'll probably find yourself wanting to access these interfaces from your mobile device. I have an iPhone, so all the screenshots will be from that, but since these are all webapps, this should work from any device.
#### ruTorrent
A mobile plugin was created by <a href="https://github.com/zebraxxl" target="_blank">zebraxxl</a>, but it appears he has abandoned it. I have created a fork of <a href="https://github.com/xombiemp/rutorrentMobile" target="_blank">rutorrentMobile</a> and made a number of enhancements.
The update-rutorrent script is set to automatically install this plugin so it should already be installed. Now from your mobile browser, browse to https://yourdomain.com/rutorrent and you should see the mobile interface for rutorrent. Add to your mobile home screen to create a web app.  
[[images/rutorrent/rutorrentMobile.png]]
#### Sickbeard
When you access Sickbeard from an iOS web app, on the home screen, every link you click will send you out of the web app an open in Safari. To fix that place this code, from <a href="https://gist.github.com/kylebarrow/1042026" target="_blank">kylebarrow Gist</a>, in the ```<head>``` section of *~/.sickbeard/data/interfaces/default/inc_top.tmpl*
```
        <meta name="apple-mobile-web-app-capable" content="yes" />
        <script type="text/javascript">
            // Mobile Safari in standalone mode
            if(("standalone" in window.navigator) && window.navigator.standalone){
             
                // If you want to prevent remote links in standalone web apps opening Mobile Safari, change 'remotes' to true
                var noddy, remotes = false;
                
                document.addEventListener('click', function(event) {
                    
                    noddy = event.target;
                    
                    // Bubble up until we hit link or top HTML element. Warning: BODY element is not compulsory so better to stop on HTML
                    while(noddy.nodeName !== "A" && noddy.nodeName !== "HTML") {
                        noddy = noddy.parentNode;
                    }
                    
                    if('href' in noddy && noddy.href.indexOf('http') !== -1 && (noddy.href.indexOf(document.location.host) !== -1 || remotes))
                    {
                        event.preventDefault();
                        document.location.href = noddy.href;
                    }
                
                },false);
            }
        </script>
```
Now from your mobile browser, browse to https://yourdomain.com/sickbeard and you should see the interface for Sickbeard. Add to your mobile home screen to create a web app.  
[[images/sickbeard/sickbeardMobile.png]]
#### CouchPotato
There is nothing special required for CouchPotato. Just from your mobile browser, browse to https://yourdomain.com/couchpotato and you should see the mobile interface for CouchPotato. Add to your mobile home screen to create a web app.  
[[images/couchpotato/couchpotatoMobile.png]]

### BitTorrent Sync watch folders
If you haven't heard about <a href="http://www.bittorrent.com/sync" target="_blank">BitTorrent Sync</a> yet, go read about it. It is awesome! It's like Dropbox, but instead of syncing to the cloud first, the folders sync from Peer to Peer. We can set up BitTorrent Sync on our watch directory so that we are able to drop .torrent files into those directories from any device. On iOS for instance, you can download a .torrent file in Safari and then use the Open with... option to place the file in one of the watch folders, depending on the category. Then BitTorrent Sync will sync that file to all the Peers connected to it, includng our Ubuntu server, which means the .torrent file will be downloaded to the correct watch folder and picked up by rutorrent immediately!
```
cd ~

wget http://download-lb.utorrent.com/endpoint/btsync/os/linux-x64/track/stable -O btsync_x64.tar.gz

sudo tar xvzf btsync_x64.tar.gz -C /usr/local/bin/ btsync

rm btsync_x64.tar.gz

mkdir ~/.config/btsync

btsync --dump-sample-config > ~/.config/btsync/config.json

sudo wget https://raw.github.com/xombiemp/ultimate-torrent-setup/master/btsync -P /etc/init.d/

sudo chmod +x /etc/init.d/btsync

sudo update-rc.d btsync defaults

```
Edit */etc/init.d/btsync* and change the following to your user name:

>BTSYNC_USERS="YOURUSER"

Edit *~/.config/btsync/config.json*
Change the following to what you want:
>"device_name": "My Sync Device"

Change the following to /home/YOURUSER/.config/btsync/
>"storage_path" : "/home/user/.sync"

Comment out the login and password sections under webui and remove the comma after the listen line so it looks like:
```
  "webui" :  
  {  
    "listen" : "0.0.0.0:8888"  
    // "login" : "admin",  
    // "password" : "password"  
  }
```

Add the following to */etc/apache2/sites-available/apache-portal.conf* under the &lt;VirtualHost *:443&gt; section and change the SessionCryptoPassphrase to what the others are.
```
    <Location /btsync>
        Require valid-user
        AuthType form
        AuthFormProvider file
        AuthFormLoginSuccessLocation /btsync
        AuthUserFile "/etc/apache2/passwd"
        AuthName "My Login"
        Session On
        SessionMaxAge 1800
        SessionCookieName session path=/
        SessionCryptoPassphrase CHANGEME
        ErrorDocument 401 /login.html
        ProxyPass http://localhost:8888
        ProxyPassReverse http://localhost:8888
        RequestHeader set X-Forwarded-Proto "https"
        RequestHeader set X-Forwarded-Port "443"
    </Location>
```
and add this under the &lt;VirtualHost *:443&gt; &lt;Directory /var/www&gt; section
```
        Redirect permanent /gui /btsync/gui
```

```
 sudo service btsync start
 
 sudo service apache2 restart
 
```

Now browse to https://yourdomain.com/btsync  
Click the Add Folder button:  
[[images/btsync/addFolder.png]]  
Click Generate to generate a secret for this folder and then browse to your watch directory. In our example it is /data/torrent/watch/. Then click the Add button.

Now click the gear cog to set the Folder Settings:  
[[images/btsync/FolderPreferences.png]]  
Configure it how you want. This is how I have mine configured.

Now you can click on the Secret / QR button to add your desktop and any mobile devices you want.  
When you download a torrent click the Open in BitTorrent Sync option and then the BitTorrent Sync app will launch.  
[[images/btsync/OpenIn.png]]  
Just browse to the correct watch folder, based on the category of torrent, and then it will sync back to your Ubuntu server and be picked up and started immediately by rutorrent and receive the correct label based on the folder you placed it in.