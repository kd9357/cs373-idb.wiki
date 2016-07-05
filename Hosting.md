#How we set up the Hosting

#Part One: Finding a good starting place
For the setting up Hosting, we mainly followed the two PDF's linked by Brandon Smith and Aseal Yousuf, which are [Smith Pdf](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-flask-application-on-an-ubuntu-vps) and [Yousuf Pdf](https://utexas.instructure.com/courses/1167842/files/39531511/download) respectively. 

#Part Two:The initial setup
After that, before setting up the server, we first set up the domain using namecheap, which ended up being 
[our website](https://dcdatabase.me) and set up the initial group account on digital ocean, a hosting website. Then, we connected our website to point to the digital ocean servers before starting the digital ocean setup.

#Part Three: Details: Going through each instruction:
From there, we started by going through the sections of the hosting guide. We made the server called GroupSix,
which has the follow specifications

| Memory       | Disk Size      | Server Location |    Server Type     |
| ------------- |:-------------:| ---------------:|-------------------:|
| 512MB         | 20 GB         |        NYC2     | Ubuntu 14.04.4 x64 |



our Wsgi File

```python
#!/usr/bin/python
import sys
import logging
logging.basicConfig(stream=sys.stderr)
sys.path.insert(0,"/var/www/dc/")
from dc import app as application
application.secret_key = 'Add your secret key'
```

our __init__.py
```python
 import os
 from flask import Flask, render_template, send_from_directory
 app = Flask(__name__)
 app._static_folder = "/var/www/dc/dc/static/"


 @app.route("/")
 def hello():
    return render_template("index.html", title = 'DC Database')


 @app.route('/static/js/<path:path>')
 def send_js(path):
     return send_from_directory('js', path)

 @app.route('/static/img/<path:path>')
 def send_img(path):
     return send_from_directory('img', path)

 @app.route('/characters/<path:path>')
 def send_character(path):
     return render_template('/characters/' + path)

 @app.route('/comics/<path:path>')
 def send_comic(path):
     return render_template('/comics/' + path)

 @app.route('/creators/<path:path>')
 def send_creator(path):
     return render_template('/creators/' + path)

 @app.route('/movies/<path:path>')
 def send_movie(path):
     return render_template('/movies/' + path)

 @app.route('/shows/<path:path>')
 def send_show(path):
     return render_template('/shows/' + path)

 @app.route('/teams/<path:path>')
 def send_team(path):
     return render_template('/teams/' + path)

 @app.route('/<path:path>')
 def send_model(path):
     return render_template('/' + path)


 if __name__ == "__main__":
     app.run()
```

Apache Set Up:
```html
 <VirtualHost *:80>
 		ServerName dcdatabase.me
		ServerAdmin testadmin@dcdatabase.me
 		WSGIScriptAlias / /var/www/dc/dc.wsgi
		<Directory /var/www/dc/dc/>
			Order allow,deny
 			Allow from all
 		</Directory>
 		Alias /static /var/www/dc/dc/static
 		<Directory /var/www/dc/dc/static/>
			Order allow,deny
 			Allow from all
 		</Directory>
 		ErrorLog ${APACHE_LOG_DIR}/error.log
 		LogLevel warn
		CustomLog ${APACHE_LOG_DIR}/access.log combined
 </VirtualHost>
```








