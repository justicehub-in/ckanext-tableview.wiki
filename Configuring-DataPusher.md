## Development Configuration

1. [Install required Packages](https://docs.ckan.org/projects/datapusher/en/latest/development.html)

`sudo apt-get install python-dev python-virtualenv build-essential libxslt1-dev libxml2-dev zlib1g-dev git libffi-dev`

2. Create Virtual Environment and Activate

```
virtualenv --python=/usr/bin/python2.7 /usr/lib/ckan/datapusher
. /usr/lib/ckan/datapusher/bin/activate
```

3. Get Code

```
git clone https://github.com/ckan/datapusher
cd datapusher
```

4. Install dependencies

```
pip install -r requirements.txt
pip install -e .
```

5. [Configuration](https://docs.ckan.org/projects/datapusher/en/latest/ckan-config.html)

In configuration file, generally `/etc/ckan/default/production.ini` or `development.ini`, configure:

```
ckan.datapusher.url = http://0.0.0.0:8800/
```

Add `datapusher` in plugins:

`ckan.plugins = <other plugins> datapusher`

Also make sure that `ckan.site_url` is setup correctly

6. Execute

`python datapusher/main.py deployment/datapusher_settings.py`

7. (Optional) If you encounter error like:

```
Traceback (most recent call last):
  File "datapusher/main.py", line 5, in <module>
    from datapusher import jobs
  File "/home/shashank/github/ckan/datapusher/datapusher/jobs.py", line 28, in <module>
    locale.setlocale(locale.LC_ALL, locale=(lang, encoding))
  File "/usr/lib/python2.7/locale.py", line 581, in setlocale
    return _setlocale(category, locale)
locale.Error: unsupported locale setting
```

Then execute: `export LC_ALL=C`

## Production Configuration

**Production configuration is WIP, need testing**

For production, make sure CKAN configuration is done from [Link](https://docs.ckan.org/projects/datapusher/en/latest/ckan-config.html)

1. [Installing DataPusher](https://docs.ckan.org/projects/datapusher/en/latest/deployment.html)

```
# Install requirements for the DataPusher
sudo apt install python3-venv python3-dev build-essential
sudo apt-get install python-dev python-virtualenv build-essential libxslt1-dev libxml2-dev git libffi-dev

# Create a virtualenv for datapusher
sudo python3 -m venv /usr/lib/ckan/datapusher

# Create a source directory and switch to it
sudo mkdir /usr/lib/ckan/datapusher/src
cd /usr/lib/ckan/datapusher/src

# Clone the source (this should target the latest tagged version)
sudo git clone -b 0.0.17 https://github.com/ckan/datapusher.git

# Install the DataPusher and its requirements
cd datapusher
sudo /usr/lib/ckan/datapusher/bin/pip install -r requirements.txt
sudo /usr/lib/ckan/datapusher/bin/python setup.py develop
```

And then:

```
# Where development.ini / production.ini configuration files are present
sudo cp deployment/datapusher.wsgi /home/ubuntu/ckan/etc/default/
sudo cp deployment/datapusher_settings.py /home/ubuntu/ckan/etc/default/

sudo cp deployment/datapusher.conf /etc/apache2/sites-enabled/datapusher.conf
sudo sh -c 'echo "NameVirtualHost *:8800" >> /etc/apache2/ports.conf'
sudo sh -c 'echo "Listen 8800" >> /etc/apache2/ports.conf'
sudo a2ensite datapusher
sudo systemctl reload apache2
```

2. [Configure datapusher configuration in apache](https://stackoverflow.com/a/45762801/3523510n): `/etc/apache2/sites-enabled/datapusher.conf` as:

```
<Directory /etc/ckan>
   Options All
   AllowOverride All
   Require all granted
</Directory>
```

Hence finally `datapusher.conf` should look like:
```
<VirtualHost 0.0.0.0:8800>

    ServerName ckan

    # this is our app
    WSGIScriptAlias / /etc/ckan/datapusher.wsgi

    # pass authorization info on (needed for rest api)
    WSGIPassAuthorization On

    # Deploy as a daemon (avoids conflicts between CKAN instances)
    WSGIDaemonProcess datapusher display-name=demo processes=1 threads=15

    WSGIProcessGroup datapusher

    ErrorLog /var/log/apache2/datapusher.error.log
    CustomLog /var/log/apache2/datapusher.custom.log combined

</VirtualHost>
<Directory /etc/ckan>
   Options All
   AllowOverride All
   Require all granted
</Directory>
```

2. For SSL Verification: [Link](https://docs.ckan.org/projects/datapusher/en/latest/using.html#configuring-ssl-verification)


Docker reference: [Pull Request](https://github.com/ckan/datapusher/pull/110/files) [File](https://github.com/ckan/datapusher/blob/a1bed528bc6cc14b542abb3948bd2e1aefb689b5/Dockerfile)

For logs: `tail -f /var/log/apache2/ckan_default.error.log`

Useful link:
1. https://stackoverflow.com/questions/23988337/ckan-permission-denied-in-apache2-4-7-datapusher
2. https://github.com/ckan/ckan/issues/4116