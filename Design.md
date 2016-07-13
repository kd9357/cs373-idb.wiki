#Phase Two Restful API

In Phase two, our group began the process of implementing the restful API for our website. At the end, we managed to implement an API structure that is very familiar to the API structure that is used as the websites that already use API, which returns a json file of available information in our website and database.

#How we got the data

First and formost, the data from the api was gotten from the database that is used to store information for our website. The database, which is using sqlalchemy and postgresql as its bases, is described in other sections of this wiki. Then, with this database loaded and in place, we then begin the process of extracting the data for API usage. With the models.py class, which has the attributes and models for each model in our relations/database, we load each of tables and rows in the database into the model it belongs,parses each individual character into a character model, show into a show model, etc. An example of this is shown below, with each attribute loaded into the class it belongs
```python
class Character(db.Model, Base):

    """
    DC characters with attributes title, hero/villain alias, an image,
    their alignment, and other information
    """

    __tablename__ = 'characters'

    
    title = db.Column(db.String(50), primary_key=True)
    image = db.Column(db.String(250))
    universes = db.Column(ARRAY(db.String(100)))
    gender = db.Column(db.String(50))
    aliases = db.Column(ARRAY(db.String(100)))
    creators = db.Column(ARRAY(db.String(100)))
    identity = db.Column(db.String(50))
    real_name = db.Column(db.String(50))
    debut = db.Column(db.String(50))
    affiliation = db.Column(ARRAY(db.String(100)))
    alignment = db.Column(db.String(50))

    def __init__(self, title, alias, image, alignment, creators, identity, real_name, universe, status, gender, debut, aliases):
        """
        Initialize the character
        """
        self.title = title
        self.aliases = aliases
        self.image = image
        self.alignment = alignment
        self.creators = creators
        self.identity = identity
        self.real_name = real_name
        self.universes = universe
        self.gender = gender
        self.debut = debut

```

After the character is loaded into the class, we create a schema for each object using the CreationSchema class for each category, which creates the schema for each class that it must follow. Then we move over to the other factor in the api creation, the app.py file.

In the app.py file, we first get all of the information for each category by querying it all from the database and saving it in {category}_query. Then, we dump the information (and loading into each class as stated above) by using {category}_schema.dump to dump all of the information into the schema. Then, we covert the data into json and return it. Then, this data is routed into the web pages that will be described below.
   



Example of Character JSON creation for the final webpage:
```python
class CharacterList(Resource):
       #Function for a GET request
       def get(self):
        #Query the database and return all users
        character_query = Character.query.all()
        #Serialize the query results in the JSON API format
	char_scheme = characters_schema.dump(character_query)
        results = jsonify({'Characters':char_scheme.data})
        return results
```
#How the API will work

As of now, we have set up the structure so that there are two types of API calls you could make in the future to our database, `GET https://dcdatabase.me/api/{category}` and ` GET https://dcdatabase.me/api/{category}/{name}`, with the second link being the direct link to the website. When you call these directly, you will get back a json dictionary object that contains the relevant information that was requested.

For now, the categories that you could choose from on the website are Creators, Movies, Shows, Comics, Characters, and Teams, while the name would be the specific name for a character

#First example Call
For the first example, this API call when responded will return the information about all articles or items in that specific category you have specified. Suppose that you wanted to get all of the television shows that are currently displayed on the site, you would go to https://dcdatabase.me/shows and as a response you would receive back a json object that looks like this, for example


> [
>   {
>     "creators": null, 
>     "featured_characters": "[u'Stephen Amell']", 
>     "first_air_date": "October 10 2012", 
>     "image": "http://vignette3.wikia.nocookie.net/video151/images/9/95/Arrow_Fan_Brain_-_Blind_Spot_Trivia/revision/latest?cb=20140123200110", 
>     "last_air_date": null, 
>     "running_time": null, 
>     "title": "Arrow (TV Series)"
>   }, 
>   {
>     "creators": "[u'Greg Berlanti']", 
>     "featured_characters": "[u'Flash']", 
>     "first_air_date": "October 7th 2014", 
>     "image": "http://vignette3.wikia.nocookie.net/video151/images/e/e4/The_Flash_-_SDCC_Fan_Reaction/revision/latest?cb=20140724180018", 
>     "last_air_date": null, 
>     "running_time": null, 
>     "title": "The Flash (2014 TV Series)"
>   }, 
>   {
>     "creators": "[u'Sam Register', u'Glen Murakami', u'Warner Bros. Entertainment', u'Inc.', u'Sander Schwartz']", 
>     "featured_characters": "[u'Unknown']", 
>     "first_air_date": "July 19 2003", 
>     "image": "http://vignette2.wikia.nocookie.net/marvel_dc/images/f/fe/Teen_Titans_animated_1.JPG/revision/latest?cb=20060326050526", 
>     "last_air_date": "January 16 2006", 
>     "running_time": "22 min.", 
>     "title": "Teen Titans (TV Series)"
>   }, 
> .... ]


, where inside the json object is detailed information about each television show that is on the wiki at the moment. To get the a certain character's information, you would first pull the json file from our webpage and then parse the json, by going through the list and using the keys inside the dictionary to get what information you want. For example, if you wanted to get all the running times to compare them, you would go through each of the dictionaries in the list and use the key ['running_time'] for access to each.
There is currentally six pages on the database for each model, shows, characters,teams,comics, movies,and creators.

#Second example call
The second type of call is very similar to the first, except that this time you are getting detailed information about one item in a specific category, such as a certain character or certain movie. Suppose that you want to get the information in a readable format for the 2004 batman television show, then you would go to 
dcdatabase.me/Batman_(2004_TV_Series) and you would receive information very similiar to the format described below

> {
>     "creators": "[u'Michael Goguen', u'Jeff Matsuda', u'Glen Murakami', u'Alan Burnett']", 
>     "featured_characters": "[u'Batman']", 
>     "first_air_date": "September 11 2004", 
>     "image": "http://vignette2.wikia.nocookie.net/marvel_dc/images/7/7e/Batman_animated_series_2004.jpg/revision/latest?cb=20060510203135", 
>     "last_air_date": "March 8 2008", 
>     "running_time": "20 minutes", 
>     "title": "Batman (2004 TV Series)"
>   }

This data will be the same as the data from the same as the data from the full categories page, except this time it return data from only a singular source, so you can pull specific data if needed.

#Bad Call
When an attempt to access a page or url that does not exist on the website in an API call, the webpage will return an empty json file with no dictionaries. Such a file will look like the one located below

> [
>
> ]

This means that any program or user that is expecting an json file back will not be deterred by a 404 page or any other possible data that might cause errors.

#Final Summary

As of the end of phase two, this is what the API looks like for the website. The user has access to get individual pages of json data or has access to get large tables of all of a certain category of data. And if the user attempts to access a page that does not exist, then they will get an empty json file. This means that a bad request will not return a 404 page and ruin possible programs scraping all of the data.