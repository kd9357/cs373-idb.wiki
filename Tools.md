#Front End Tools
##Bootstrap
Bootstrap is a combination of javascript,html, and css code designed to help build front end or user end compontents. Our group used Bootstrap in our project to create the carousel as seen on the front page of the website, and to help create what is the user friendly page that is located on every page of our website.
##Javascript
Our group used javascript libraries, such as AngularJS and JQuery, to add dynamic or client side behavior to html pages. The libraries for javascript we used helped us create the html pages in a much simpilier and faster way then it would have using html.
##HTML
Our front end files are written in html, which is a standard mark up that is used to create web pages. This along with bootstrap and javascript help create the web page that the user will see.
#Back End

##Flask
Our group used flask, a micro web framework written in python, to write and set up the web application. We used flask on digital ocean to connect [our domain](https://dcdatabase.me) with the flask framework so that we could easily route and set up the web pages. 
Example routing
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

 @app.route('/static/css/<path:path>')
 def send_css(path):
     return send_from_directory('css', path)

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
##SQLAlchemy
We used SQLAlchemy in our project as a SQL like structure in python, in order to store and easily access the various attributes and the models themselves for the project. This structure made it very easy to map our models and attributes to a database in python. Example code using SQLAlchemy can be shown below

```python
  __tablename__ = 'characters'

  id = Column(db.Integer, primary_key=True)
  name = db.Column(db.String(50))
  alias = db.Column(db.String(50))
  image = db.Column(db.String(250))
  alignment = db.Column(db.String(50))

```
##Python
Our group used python to write some of the classes and functions that were used in the process of making the website, including creating the Models.py, which was used in making the databases above. Finally, our unit tests which were used to check to make sure the website and the database ( accessing and creation) were running correctly and smoothly

Example unit tests:
```python
def test_character_1(self):
		c = Character.query.filter_by("Bruce Wayne")
		self.assertEqual (c.name, "Bruce Wayne")
		self.assertEqual (c.alias, "Batman")
		self.assertEqual (c.alignment, "Good")
		self.assertEqual (c.creators, 2)
		self.assertEqual (c.affiliation, 6)
```

#Other
##Digital Ocean
Our group used Digital Ocean to host and manage the web application and its environments
##NameCheap
Our group used NameCheap to acquire the domain by which the web application can be accessed
#Aapiary.io
Our group used Apiary.io to write, design, prototype, and document the Restful API that we are likely going to implement during the second phase of this project
##Github
Our group is using github as the main repository for the files of the project as will as the the place for accessing and storing other items, including this wiki.
##DC wikia
[Link to wikia](http://dc.wikia.com/wiki/DC_Comics_Database) is the site that we retrieve the information for our database from by using API calls. 
##Slack 
Used by our group to communicate details about the project, such as what needs to be implemented and what needs to be fixed. 