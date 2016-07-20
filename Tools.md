#Front End Tools
##Bootstrap and CSS
Bootstrap is a combination of javascript,html, and css code designed to help build front end or user end compontents. Our group used Bootstrap in our project to create the carousel as seen on the front page of the website, and to help create what is the user friendly page that is located on every page of our website.
pt we used helped us create the html pages in a much friendly and faster way then it would have using html.

We also used css to help align the headers and titles on the webpage. This is used to present the document or page in a better layout
```CSS
.chara-header img{
	margin-top:40px;
  	text-align: center;
    border: 10px solid black;
}

.chara-header .chara-name{
    margin-top:40px;
    text-align:left;
    font-size: 40px;
    font-weight: 700px;
}
.chara-header .panel-heading{
    text-transform: uppercase;
    font-size: 20px;
    font-weight: 700px;
}

.chara-header .panel p{
    margin-left: 15px;
    font-size: 15px;
}
```

Then, for bootstrap we use the following bootstrap for most of the sites can be found in 

> cs373-idb/blob/webbranch/models/js/bootstrap.min.js .

##HTML and Javascript
Our front end files were written in a contribution of html and angular JS. In order to do this , we have a static html format that each page will follow, but then each of the pages will have specific information that is loaded into the pages using angulasJS. An example is shown below
```HTML
<link href="static/css/character.css" rel="stylesheet" type="text/css">
    <div class="chara-container container">
        <div class="chara-header">
        <div class = "row">
            <div class="col-md-3">
            <img class = "img-rounded" src = "{{image}}">
            </div>

            <div class="col-md-2"></div>
            <div class="col-md-4">
            <div class="chara-name"><b>{{name}}</b></div>
            <table class="table">
                <tr>
                    <th>Real Name</th>
                    <th>
                        <p>{{reallyName}}</p>
                    </th>
                </tr>
                <tr>
                    <th>Gender</th>
                    <th>
                        <p>{{gender}}</p>
                    </th>
                </tr>
                <tr>
                    <th>Allignment</th>
                    <th>
                        <p>{{allignment}}</p>
                    </th>
                </tr>

            </table>
            <div class="panel panel-default">
               <div class="panel-heading"><b>Affiliates</b></div>
                <a ng-repeat="team in affiliation" href = "/#/teams/{{team}}">
                <p>{{team}}</p>
                </a>
            </div>
             <div class="panel panel-default">
              <div class="panel-heading"><b>Creator</b></div>
                	<a ng-repeat="creator in creators" href = "/#/creators/{{creator}}">
                	<p>{{creator}}</p>
                	</a>
            </div>
            <div class="panel panel-default">
               <div class="panel-heading"><b>Aliases</b></div>
                <a ng-repeat="ally in aliases" href = "/#/characters/{{ally}}">
                <p>{{ally}}</p>
                </a>
            </div>
           </div>
       </div>
       </div>
     </div>
```
Where for each page, the information inside of {{}} is loaded from the database and put into the html page as described. 

Then, for the dynamic category for each table, we then use angularJS modules to make the tables, using the following piece of code in the controller module
```HTML
var app = angular.module('dcdatabase', [
    'ngTouch',
    'ui.grid',
    'ui.router',
    'ui.grid.pagination'   
])
```



#Back End

##Flask
Our group used flask, a micro web framework written in python, to write and set up the web application. We used flask on digital ocean to connect [our domain](https://dcdatabase.me) with the flask framework so that we could easily route and set up the web pages. 
Example routing for API in app.py
```python
 @app.route('/', defaults={'path':''})
@app.route('/<path:path>')
def index(**kwargs):
    return send_file('index.html')

#Define API endpoints
#Map classes to API endpoints
api.add_resource(CharacterList, '/characters.json')
api.add_resource(TeamsList, '/teams.json')
api.add_resource(ShowsList, '/shows.json')
api.add_resource(MoviesList, '/movies.json')
api.add_resource(ComicsList, '/comics.json')
api.add_resource(CreatorsList, '/creators.json')
api.add_resource(CharacterUpdate, '/characters/<string:id>.json')
api.add_resource(TeamsUpdate, '/teams/<string:id>.json')
api.add_resource(ShowsUpdate, '/shows/<string:id>.json')
api.add_resource(MoviesUpdate, '/movies/<string:id>.json')
api.add_resource(ComicsUpdate, '/comics/<string:id>.json')
api.add_resource(CreatorsUpdatget any of the six models inside of the database using
> select e, '/creators/<string:id>.json')

if __name__ == "__main__":
    app.run()

```

We also added routing for individual pages, categories pages, and other pages that might be of use inside of dcdatabase.py
An example of a specific character
```python
@app_instance.route('/api/characters/<int:id>', methods=['GET'])
def get_character(id):
  request = Character.query.filter_by(id=id).first()
  if request is None:
    abort(404)
  return jsonify(request.to_json(list_view=True))
```
or an of a category page
```python
@app_instance.route('/api/teams/<int:page>', methods=['GET'])
@app_instance.route('/api/teams', methods=['GET'])
def get_teams(page=1):
    request = Teams.query.paginate(page=page, per_page=25)
    teams = request.itemson digital ocean.
    return jsonify({'teams':[team.to_json() for team in teams]})
```

Then, the index page for the front of the site can be routed like this also inside dcdatabase.py
```python
@app_instance.route('/', methods=['GET'])
def index():
  return send_file('index.html')
```
##SQLAlchemy and postgresql
We used SQLAlchemy in our project as a SQL like structure in python, in order to store and easily access the various attributes and the models themselves for the project. This structure made it very easy to map our models and attributes to a database in python. In order to use sql alchemy, first we had to create the database. Using a user called postgres on the server, we then created a database called dcdatabase on the server. We then created a public schema for the database. Then, using python, we crate all of the tables and attributes in the database. This is run when we parse the api and populate the database located on the digital ocean server.
```python
engine = create_engine('postgresql://postgres:psql@localhost:5432/dcdatabase')
metadata = MetaData()
comics = Table('comics',metadata, 
	Column('title',String,primary_key=True),
	Column('image',String),
	Column('locations',postgresql.ARRAY(String)),
	Column('release_date',String),```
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

###How to access the database inside of the server
In order to access the database inside of the server, first you have to change user to postgres. Then, inside of postgres, you then access the database using
*  psql dcdatabase

which will then give you access to the database. 
Then, you can get any of the six models inside of the database using

> select * from {categories};

Which return the table for that character.

##Python
Our group used python to write some of the classes and functions that were used in the process of making the website, including creating the Models.py, App.py, and the parser which was used in making the databases above. Finally, our unit tests which were used to check to make sure the website and the database ( accessing and creation) were running correctly and smoothly.  We will go into detail for each below

In unit tests, we used python and sqlalchemy/postgresql in order to test to see that the database populated its values with the correct values. An example is shown below

###Unit Tests
Example unit tests: Checks to see if you can correctly create, store, insert, and then delete values from a database by making a database and that it all works in the correct order.

Making 
```python
#Connecting and removing all tables 

conn = sqlite3.connect('test.db')
	conn.execute("DROP TABLE IF EXISTS Creators")
	conn.execute("DROP TABLE IF EXISTS Teams")
	conn.execute("DROP TABLE IF EXISTS Comics")
	conn.execute("DROP TABLE IF EXISTS Movies")
	conn.execute("DROP TABLE IF EXISTS Shows")
	conn.execute("DROP TABLE IF EXISTS Characters")

    
```
```python
#Creating an example table

	conn.execute('''CREATE TABLE Creators
	   (title 		  Text  PRIMARY KEY     NOT NULL,
	   birth_date         TEXT   ,
	   first_publication, 		Text  )''')
    
```
```python
#Connecting to the database and testing added values 

	conn = sqlite3.connect('test.db')
		conn.execute("INSERT INTO Creators (title,birth_date,first_publication) VALUES ( 'William Moulton Marston','May 9th 1893','All-Star Comics #8' )")
		capt  = conn.execute("SELECT * from Creators")
		co = capt.fetchone() 
		self.assertEqual(co[0], 'William Moulton Marston')
		self.assertEqual(co[1], "May 9th 1893")
		self.assertEqual(co[2], "All-Star Comics #8")
		conn.execute("DELETE from Creators")
		conn.commit()
		conn.close() 
```

###API to database
We also used python as the main parser for getting all of the information for the api calls. 
Using python, we got the data from the API's we were acquiring the information for. Then, we parsed the json file that results into a readable format. We then went through the data in the that json file and parsed the data based on revelant catagories that we could get. Because the API call that we got the information for had stored some of the vital information in an unparsed html format inside of the json file, we first had to parse that html file. Then, we get the relevant information in that file and store that inside of a dictionary that will mock a creation of a table of the database. Once the file has been completely parsed and all of the relevant information is stored, we then store the data inside of the database created by sqlalchemy based on the primary key or title of each. After, we end the connection. The calls are run inside a method, which also uses threading in order to load the API data and then parse the data in a faster time, so it can do both concurrently.

An example connection to another api is shown below
```python
def tried(url,id):
	try:
		response = urlopen(url) 
		data = json.loads(response.read().decode("utf-8"))
		datas[id] = data 
		return data
	except:
		pass
```

Where the url is the url of the API call, id is the article id, and the data is stored in a structure for future use.
and example threading
```python
_thread.start_new_thread(read_url, (url,))
```
where it creates a new thread to read the data from the url and store it for future use
###Other uses of python
We also used python in other various aspects of the building of this website, including the founding of an api, and many other things

#Plan it Poker 
We scored each story with each unit being an half an hour. So an average score of 6 would an estimated time of 3 hours.
**Story 1:** Implement the RESTful API that returns information about a model in JSON format

**Estimated Time:** 5

**Actual Time:** 3

**Story 2:** Create table pages that list out all of the instances of a model, paginated and sortable.

**Estimated Time:** 2

**Actual Time:** 1.5

**Story 3:** Create pages for each individual instance of a given model, listing out the details and attributes of the particular instance.

**Estimated Time:** 4

**Actual Time:** 1.5

**Story 4:** Create an about page that holds information of all the team members, links to auxiliary information, and a button to run unit tests.

**Estimated Time:** 0

**Actual Time:** 1

**Story 5:** Create a splash page and functioning carousel that represents the site.

**Estimated Time:** 2

**Actual Time:** 2

**Story 6:** Create a functioning navbar that collapses when re-sized and looks good on mobile devices

**Estimated Time:** 3

**Actual Time:** 1

**Story 7:** Order the search results to list AND results first, and then OR results

**Estimated Time:** 0

**Actual Time:** 2

**Story 8:** Paginate the search results, where at most 10 results are displayed on a single page at a time.

**Estimated Time:** 3

**Actual Time:** .5

**Story 9:** Implement another team's API and create a visualization using d3.js to display the information in an interesting way.

**Estimated Time:** 4

**Actual Time:** 3

**Story 10:** Implement search functionality to allow users to search all of the models and their attributes.

**Estimated Time:** 10

**Actual Time:** 10

#Other
##Digital Ocean
Our group used Digital Ocean to host and manage the web application and its environments. Using digital ocean, we were able to fiend off attacks that were attempted onto on server
##NameCheap
Our group used NameCheap to acquire the domain by which the web application can be accessed
#Apiary.io
Our group used Apiary.io to write, design, prototype, and document the Restful API that we are likely going to implement during the second phase of this project
##Github
Our group is using github as the main repository for the files of the project as will as the the place for accessing and storing other items, including this wiki. We also used github to make different branches so that each user working on the project could work on many different issues at once, on local repos or the github branch repo, and then merge the conflict together. 
##DC wikia
[Link to wikia](http://dc.wikia.com/wiki/DC_Comics_Database) is the site that we retrieve the information for our database from by using API calls and then by parsing those api calls.
##Slack 
Used by our group to communicate details about the project, such as what needs to be implemented and what needs to be fixed. 