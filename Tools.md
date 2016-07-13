#Front End Tools
##Bootstrap
Bootstrap is a combination of javascript,html, and css code designed to help build front end or user end compontents. Our group used Bootstrap in our project to create the carousel as seen on the front page of the website, and to help create what is the user friendly page that is located on every page of our website.
##Javascript
Our group used javascript libraries, such as AngularJS and JQuery, to add dynamic or client side behavior to html pages. The libraries for javascript we used helped us create the html pages in a much simpilier and faster way then it would have using html.
##HTML
Our front end files are written in html, which is a standard mark up that is used to create web pages. This along with bootstrap and javascript help create the web page that the user will see.
Example web page using bootstrap, HTML, and javascript
```HTML
<!DOCTYPE html>
<html lang="en" ng-app="index">

<head>

    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="">
    <meta name="author" content="">



       <title>DC Comic</title>
    <link rel="shortcut icon" href="{{ url_for('static', filename='img/dc.jpg') }}" type="image/png" />
       

    <!-- Bootstrap Core CSS -->
    <link href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap.min.css" rel="stylesheet">

    <!-- Custom CSS -->
    <link href="{{ url_for('static', filename='css/full-slider.css') }}" rel="stylesheet">
     <link href='http://fonts.googleapis.com/css?family=Lato:300,400,700,300italic,400italic' rel='stylesheet' type='text/css'>
    <link href='http://fonts.googleapis.com/css?family=Raleway:400,300,700' rel='stylesheet' type='text/css'>
    <link href='https://fonts.googleapis.com/css?family=Roboto+Slab:400,100,300,700' rel='stylesheet' type='text/css'>
    <link href="https://fonts.googleapis.com/css?family=Montserrat:400,700" rel="stylesheet" type="text/css">



    <!-- HTML5 Shim and Respond.js IE8 support of HTML5 elements and media queries -->
    <!-- WARNING: Respond.js doesn't work if you view the page via file:// -->
    <!--[if lt IE 9]>
        <script src="https://oss.maxcdn.com/libs/html5shiv/3.7.0/html5shiv.js"></script>
        <script src="https://oss.maxcdn.com/libs/respond.js/1.4.2/respond.min.js"></script>
    <![endif]-->

</head>


<body>

    <!-- Navigation -->
    <nav class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <!-- Brand and toggle get grouped for better mobile display -->
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1">
                    <span class="sr-only">(current)</span> Menu <i class="glyphicon glyphicon-th-list"></i>
                </button>
                <a class="navbar-brand" href="index.html">DC Comics</a>
            </div>
            <!-- Collect the nav links, forms, and other content for toggling -->
            <div id="bs-example-navbar-collapse-1" class="collapse navbar-collapse">
                <ul class="nav navbar-nav navbar-right">
                    <li>
                        <a href="about.html">About</a>
                    </li>
                    <li>
                        <a href="characters.html">Characters</a>
                    </li>
                    <li>
                        <a href="teams.html">Teams</a>
                    </li>
                    <li>
                        <a href="comics.html">Comics</a>
                    </li>
                    <li>
                        <a href="movies.html">Movies</a>
                    </li>
                    <li>
                        <a href="shows.html">Shows</a>
                    </li>
                    <li>
                        <a href="creators.html">Creators</a>
                    </li>
                </ul>
            </div>
            <!-- /.navbar-collapse -->
        </div>
        <!-- /.container -->
    </nav>

    <!-- Full Page Image Background Carousel Header -->
    <header id="myCarousel" class="carousel slide">
        <!-- Indicators -->
        <ol class="carousel-indicators">
            <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
            <li data-target="#myCarousel" data-slide-to="1"></li>
            <li data-target="#myCarousel" data-slide-to="2"></li>
        </ol>

        <!-- Wrapper for Slides -->
        <div class="carousel-inner">
            <div class="item active">
                <!-- Set the first background image using inline CSS below. -->
                <div class="fill" style="background-image:url('http://www.moviezgoing.com/wp-content/uploads/2016/03/IMG_3873.jpg');"></div>
                <div class="carousel-caption">
                </div>
            </div>
            <div class="item">
                <!-- Set the second background image using inline CSS below. -->
                <div class="fill" style="background-image:url('https://i.ytimg.com/vi/D7nBPKGFxTs/maxresdefault.jpg');"></div>
                <div class="carousel-caption">
                </div>
            </div>
            <div class="item">
                <!-- Set the third background image using inline CSS below. -->
                <div class="fill" style="background-image:url('http://images.freecreatives.com/wp-content/uploads/2016/03/Batman-Arkham-Knight-Wallpaper.jpg');"></div>
                <div class="carousel-caption">
                </div>
            </div>
        </div>

        <!-- Controls -->
        <a class="left carousel-control" href="#myCarousel" data-slide="prev">
            <span class="icon-prev"></span>
        </a>
        <a class="right carousel-control" href="#myCarousel" data-slide="next">
            <span class="icon-next"></span>
        </a>

    </header>

    <!-- jQuery -->
    <script src="{{ url_for('static', filename='js/jquery.js') }}"></script>

    <!-- Bootstrap Core JavaScript -->
    <script src="{{ url_for('static', filename='js/bootstrap.min.js') }}"></script>

    <!-- Script to Activate the Carousel -->
    <script>
    $('.carousel').carousel({
        interval: 4000 //changes the speed
    });
    </script>

</body>

</html>
```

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
##SQLAlchemy and postgresql
We used SQLAlchemy in our project as a SQL like structure in python, in order to store and easily access the various attributes and the models themselves for the project. This structure made it very easy to map our models and attributes to a database in python. In order to use sql alchemy, first we had to create the database. Using a user called postgres on the server, we then created a database called dcdatabase on the server. We then created a public schema for the database. Then, using python, we crate all of the tables and attributes in the database
```python
engine = create_engine('postgresql://postgres:psql@localhost:5432/dcdatabase')
metadata = MetaData()
comics = Table('comics',metadata, 
	Column('title',String,primary_key=True),
	Column('image',String),
	Column('locations',postgresql.ARRAY(String)),
	Column('release_date',String),
	Column('featured_characters',postgresql.ARRAY(String)),
	Column('creators',postgresql.ARRAY(String)),schema=None
	)
characters = Table('characters',metadata, 
	Column('title',String,primary_key=True),
	Column('image',String),
	Column('universes',postgresql.ARRAY(String)),
	Column('gender',String),
	Column('aliases',postgresql.ARRAY(String)),
	Column('creators',postgresql.ARRAY(String)),
	Column('identity',String),
	Column('real_name',String),
	Column('debut',String),
	Column('affiliation',postgresql.ARRAY(String)),
	Column('alignment',String),schema=None
	)
teams = Table('teams',metadata, 
	Column('title',String,primary_key=True),
	Column('image',String),
	Column('universes',postgresql.ARRAY(String)),
	Column('creators',postgresql.ARRAY(String)),
	Column('identity',String),
	Column('status',String),
	Column('debut',String),
	Column('team_leaders',postgresql.ARRAY(String)),
	Column('enemies',postgresql.ARRAY(String)),
	Column('release_date',String),schema=None
	)
movies = Table('movies',metadata, 
	Column('title',String,primary_key=True),
	Column('image',String),
	Column('creators',postgresql.ARRAY(String)),
	Column('featured_characters',postgresql.ARRAY(String)),
	Column('running_time',String),
	Column('budget',String),
	Column('release_date',String),schema=None
	)

shows = Table('shows',metadata, 
	Column('title',String,primary_key=True),
	Column('image',String),
	Column('creators',postgresql.ARRAY(String)),
	Column('running_time',String),
	Column('first_air_date',String),
	Column('featured_characters',postgresql.ARRAY(String)),
	Column('last_air_date',String),schema=None
	)
creators = Table('creators',metadata, 
	Column('title',String,primary_key=True),
	Column('image',String),
	Column('employers',postgresql.ARRAY(String)),
	Column('job_titles',postgresql.ARRAY(String)),
	Column('gender',String),
	Column('birth_date',String),
	Column('first_publication',String),schema=None
	)
metadata.create_all(engine)
conn = engine.connect()
```
This will create each of the tables in the postgresql database with the attributes for each category. then, after our parser gets the data from the API we use we then insert the the data into the tables using key name relations.

and example is shown below
```python
ins = comics.insert().values(title=database.get('Title'), image=database.get('Picture'),locations=database.get('Location'), release_date = database.get('Publication'), featured_characters = database.get('Featured Characters'), creators= database.get("Creators"))
```

After this , the database which we created will then be populated with six different table, each of which contain many rows of attributes based a primary key title.

##Python
Our group used python to write some of the classes and functions that were used in the process of making the website, including creating the Models.py, App.py, and the parser which was used in making the databases above. Finally, our unit tests which were used to check to make sure the website and the database ( accessing and creation) were running correctly and smoothly

Example unit tests: Checks to see if the database stores the correct information for Bruce Wayne using python and unit tests
```python

    def test_character_1(self):
        c = Characters.query.filter_by(title = "Batman (Bruce Wayne)").first()
        self.assertEqual(c.real_name, "Bruce Wayne")
        self.assertEqual(c.gender, "Male")
        self.assertEqual(c.alignment, "Good")
        self.assertEqual(c.debut, "1986")
        self.assertEqual(c.identity, "Secret Identity")
        self.assertEqual(c.creators, ["Bob Kane", "Bill Finger"])
        self.assertEqual(c.universes, ["New Earth"])
        self.assertEqual(c.aliases, ["Batman", "Insider", "Matches Malone", "Robin"])
        self.assertEqual(c.affiliation,  ['Batman Family', 'Justice League' , 'Batman Incorporated', 'Outsiders','Wayne Enterprises', \
            'Club of Heroes', 'formerly White Lantern Corps', 'Sinestro Corps'])
```

#Other
##Digital Ocean
Our group used Digital Ocean to host and manage the web application and its environments
##NameCheap
Our group used NameCheap to acquire the domain by which the web application can be accessed
#Apiary.io
Our group used Apiary.io to write, design, prototype, and document the Restful API that we are likely going to implement during the second phase of this project
##Github
Our group is using github as the main repository for the files of the project as will as the the place for accessing and storing other items, including this wiki.
##DC wikia
[Link to wikia](http://dc.wikia.com/wiki/DC_Comics_Database) is the site that we retrieve the information for our database from by using API calls. 
##Slack 
Used by our group to communicate details about the project, such as what needs to be implemented and what needs to be fixed. 