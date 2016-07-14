#Phase Two Restful API

In Phase two, our group began the process of implementing the restful API for our website. At the end, we managed to implement an API structure that is very familiar to the API structure that is used as the websites that already use API, which returns a json file of available information in our website and database.


#How we got the data

First and for most, the data from the API was gotten from the database that is used to store information for our website. The database, which is using sqlalchemy and postgresql as its bases, is described in other sections of this wiki. Then, with this database loaded and in place, we then begin the process of extracting the data for API usage. With the models.py class, which has the attributes and models for each model in our relations/database, we load each of tables and rows in the database into the model it belongs,parses each individual character into a character model, show into a show model, etc. An example of this is shown below, with each attribute loaded into the class it belongs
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


#First example Call
For the first example, this API call when responded will return the information about all articles or items in that specific category you have specified. Suppose that you wanted to get all of the television shows that are currently displayed on the site, you would go to https://dcdatabase.me/shows and as a response you would receive back a json object that looks like this, for example


 ```json
{
    "affiliation": [
      "Batman Family", 
      "Justice League", 
      "Batman Incorporated", 
      "Outsiders", 
      "Wayne Enterprises", 
      "Club of Heroes", 
      "formerly White Lantern Corps", 
      "Sinestro Corps"
    ], 
    "aliases": [
      "Batman", 
      "Insider", 
      "Matches Malone", 
      "Robin"
    ], 
    "alignment": "Good", 
    "creators": [
      "Bob Kane", 
      "Bill Finger"
    ], 
    "debut": "1986", 
    "gender": "Male", 
    "identity": "Secret Identity", 
    "image": "http://vignette4.wikia.nocookie.net/marvel_dc/images/3/33/Batman_002.jpg/revision/latest?cb=20130412165015", 
    "real_name": "Bruce Wayne", 
    "title": "Batman (Bruce Wayne)", 
    "universes": [
      "New Earth"
    ]
  }, 
  {
    "affiliation": [
      "Justice League", 
      "Flash Family", 
      "formerly Blue Lantern Corps", 
      "White Lantern Corps"
    ], 
    "aliases": [
      "The Flash", 
      "Black Flash", 
      "Parallax"
    ], 
    "alignment": "Good", 
    "creators": [
      "Carmine Infantino", 
      "Robert Kanigher"
    ], 
    "debut": "1956", 
    "gender": "Male", 
    "identity": "Secret Identity", 
    "image": "http://vignette2.wikia.nocookie.net/marvel_dc/images/4/42/Flash_0001.jpg/revision/latest?cb=20120215162610", 
    "real_name": "Bartholomew Henry \"Barry\" Allen", 
    "title": "Flash (Barry Allen)", 
    "universes": [
      "Earth-One", 
      "New Earth"
    ]
  }, 
  {
    "affiliation": [
      "Flash Family", 
      "Justice League of America", 
      "Titans", 
      "formerly Teen Titans"
    ], 
    "aliases": [
      "The Flash", 
      "Kid Flash", 
      "Kid Lantern", 
      "Professor Zoom"
    ], 
    "alignment": "Good", 
    "creators": [
      "Carmine Infantino", 
      "John Broome"
    ], 
    "debut": "1960", 
    "gender": "Male", 
    "identity": "Secret Identity", 
    "image": "http://vignette3.wikia.nocookie.net/marvel_dc/images/b/bd/Flash_Wally_West_0001.jpg/revision/latest?cb=20130711160534", 
    "real_name": "Wallace Rudolph \"Wally\" West", 
    "title": "Flash (Wally West)", 
    "universes": [
      "Earth-One", 
      "New Earth", 
      "Prime Earth"
    ]
  }, 
  {
    "affiliation": [
      "Teen Titans", 
      "formerly Sentinels of Magic", 
      "New Teen Titans"
    ], 
    "aliases": [
      "Raven", 
      "Pride", 
      "Rachel Roth"
    ], 
    "alignment": "Good", 
    "creators": [
      "George P\u00e9rez", 
      "Marv Wolfman"
    ], 
    "debut": "1980", 
    "gender": "Female", 
    "identity": "Secret Identity", 
    "image": "http://vignette3.wikia.nocookie.net/marvel_dc/images/f/f3/Raven_003.jpg/revision/latest?cb=20160207201744", 
    "real_name": "Raven", 
    "title": "Raven (New Earth)", 
    "universes": [
      "Earth-One", 
      "New Earth"
    ]
  }
 .... ]
 ```

, where inside the json object is detailed information about each television show that is on the wiki at the moment. To get the a certain character's information, you would first pull the json file from our webpage and then parse the json, by going through the list and using the keys inside the dictionary to get what information you want. For example, if you wanted to get all the running times to compare them, you would go through each of the dictionaries in the list and use the key ['running_time'] for access to each.
There is currentally six pages on the database for each model, shows, characters,teams,comics, movies,and creators.

#Second example call
The second type of call is very similar to the first, except that this time you are getting detailed information about one item in a specific category, such as a certain character or certain movie. Suppose that you want to get the information in a readable format for the 2004 batman television show, then you would go to 
dcdatabase.me/Batman_(2004_TV_Series) and you would receive information very similiar to the format described below

 ```json
[
 {
    "affiliation": [
      "Batman Inc.", 
      "Justice League", 
      "Justice League International"
    ], 
    "aliases": [
      "Batman", 
      "Jack Shaw", 
      "Matches Malone"
    ], 
    "alignment": "Good", 
    "creators": [
      "Bill Finger", 
      "Bob Kane"
    ], 
    "debut": "2011", 
    "gender": "Male", 
    "identity": "Secret Identity", 
    "image": "http://vignette2.wikia.nocookie.net/marvel_dc/images/a/a6/Batman_Vol_2_2_Variant_Textless.jpg/revision/latest?cb=20120228075313", 
    "real_name": "Bruce Wayne", 
    "title": "Bruce Wayne (Prime Earth)", 
    "universes": [
      "Prime Earth"
    ]
  }

]
 ```

This data will be the same as the data from the same as the data from the full categories page, except this time it return data from only a singular source, so you can pull specific data if needed.
#What the API will return inside of the json file

Right now, there are two types of returns in the dictionary format exist. The first is a string. This means that some of the values in the return will return key:value, where value is a string. Then, the second type of return is a an array of strings. 

Because of the way the website we got the data is set up, some of the attributes that exist for some of the models on the website do not exist for other articles of the same model for that website.Because of that, whenever you get an article that has some of these bad attributes, the database we created does not have the values that you are expected to get back in a return. As a result, we added two things for each of the types, string and string array that you might get back. If an attribute is a string and the database does not have that value, you will get back an 'Not available' string to indicate this. If you are expecting an array, you will get back an array is like the following ['Not available']. This ensures you are able to determine if the attribute exists very easily.
 
#Bad Call
When an attempt to access a page or url that does not exist on the website in an API call, the webpage will return an empty json file with no dictionaries. Such a file will look like the one located below

> {
>
> }

This means that any program or user that is expecting an json file back will not be deterred by a 404 page or any other possible data that might cause errors, and that you can determine if something has json by just accessing the web page.

#Final Summary

As of the end of phase two, this is what the API looks like for the website. The user has access to get individual pages of json data or has access to get large tables of all of a certain category of data. And if the user attempts to access a page that does not exist, then they will get an empty json file. This means that a bad request will not return a 404 page and ruin possible programs scraping all of the data.