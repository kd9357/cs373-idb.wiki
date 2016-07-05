#UML Structure of the Model

![](http://yuml.me/cde13a20.png)

##Starting Database Structures
Right now, as shown above, this structure has a lot of overlapping between different models, such as characters and movies, as certain movies have certain characters, etc. 
If any main structure had to be the main structure for the relationships in this database, it would have to be Creators, as most different types , such as Character or Movie, will have a Creator and as a result the two categories will be linked. But, our database has the characteristic that many of the models will rely and feed off of each other. For example, A creator will create Characters, which will appear in Comics, which take place in certain locations, which Teams live at that location, etc. This provides an interconnected model so that you could branch off the original item you were on in the database and reach others because they are connected by an attribute. But, not all models will have relationships with each other so this is not always possible. I will go over the main different models below.


### Model One: Characters

The first model that is in the database is the character model. This model describes a Character, or the role someone is playing in a certain Universe. The Character model can have, but does not have to include the following attributes

* 'Origin' 
* 'Members'
* 'Status'
* 'Relatives'
* 'Real Name'
* 'Universe'
* 'Current Alias'
* 'Aliases'
* 'Alignment'
* 'Publication'
* 'Creator'
* 'Editor'
* 'First Appearance'
* 'Identity'
* 'Gender'
* 'Writer'
* 'Debut'

Where the primary key would be the characters Title or Real Name. The Characters share a many to many relationship with most of the other Models, as many characters can be a part of a different models, and each different model can have a bunch of different characters. An example of this is that each character can be a part of several publications, and each of those publications could have several different characters as well. But, the Character has a one to many relationship with creators, as the character can only be created once, but each creator can create multiple characters.

### Model Two: Comics

The second model that is in the database is the comic model. This model describes a Comic, or a cartoon like story written and produced for people to read and enjoy. The Comic model can have, but does not have to include the following attributes

* 'Director'
* 'Origin'
* 'Next Issue'
* 'Colourist'
* 'Locations'
* 'Inker'
* 'Writers'
* 'Previous Issue'
* 'Editor'
* 'Cover Artist'
* 'Universe'
* 'Penciler'
* 'First Appearance'
* 'Identity'
* 'Letterer'

Where the primary key would be the title of the comic. 
Like the above relationships, the comic model shares mainly many to many relationships with the other models in the database, as there is not limitations placed on uniqueness. I.e There can multiple or have changes in each of the attributes that are presented above

### Model Three: Teams

The third model that is in the database is the Team model. This model describes a Team, or a group of characters in an reality that combine forces to complete some task(s). The Team model can have, but does not have to include the following attributes

* 'Origin'
* 'Members'
* 'Locations'
* 'Status'
* 'Alignment'
* 'Enemies'
* 'Universe'
* 'Aliases'
* 'Official Name'
* 'Creator'
* 'Team Leader(s)'
* 'Identity'

Where the primary key would be the title of the team or the team name.
Like above, the Team Model has a one to many relationship with Creator, as only one person can create the team, but that person can create multiple teams. All other relationships would be many to many relationships, as each Team can have multiple locations and characters and each location/character can have multiple teams.

### Model Four: Shows
The fourth model that is in the database is the Shows model. This model describes a Show, or a production on television involving the universe. The Shows model can have, but does not have to include the following attributes

* 'Executive Producers'
* 'Creator'
* 'Runtime'
* 'Developers'
* 'Producers'
* 'First Aired'
* 'Last Aired'
* 'Starring'
* 'Total Episodes'

Where the primary key would be the name of the show.
The show does not share very many relationships, but it has a many to many relationship with creators and many to many relationship with the characters

### Model Five: Movie
The fifth model that is in the database is the Movie model. This model describes a Movie, or a movie that was made about something involving the DC universe. Much like the Show model, The Movie model can have, but does not have to include the following attributes

* 'Budget'
* 'Locations'
* 'Writers'
* 'Editor'
* 'Composers'
* 'Universe'
* 'Aliases'
* 'Running Time'
* 'Cinematographers'
* 'Producers'
* 'Release Date'
* 'Directors'
* 'Characters'

Where the primary key is the movie name or title. The movie model shares a many to one relationship with shows, as many shows are made into different movies, but not the other way around. The movies also share a many to many relationship with the Creators and the Characters models.


### Model Six: Creators
The sixth model that is in the database is the Creator model. This model describes a Creator, or a person who was involving in the production or making of the five models above. These can range from directors of a movie to an inker of a  single comic book. The creators model can have , but is to limited to the following attributes

* 'Pseudonyms'
* 'Letterer'
* 'Colourist'
* 'Inker'
* 'Real Name'
* 'Editor'
* 'Cover Artist'
* 'Employers'
* 'Penciler'
* 'Date of Birth'
* 'First publication'
* 'Creations'
* 'Gender'
* 'Writer'
* 'Job Titles'

Where the creators real name would be the primary key. Like stated in the above relationship descriptions, the creators share a many to many relationship with Shows, Movies, Characters, Teams, and Comics. 

### The Other models

There are four other models that aren't main but are included in the diagram and the database. These are realities, events, misc., and the locations model.

#### Locations Model

The location model would be the different locations, in real life and in the DC Universe, which the characters or the creators have visited or are from.

#### Events Model

The events model would be descriptions of various events that happened in the DC Universe, such as the big bang or the end of the golden age

#### Realities Model

These would be the different Universes/Planets/Timelines that could occur in the universe. For example, if Flash went to an alternate dimension, then that dimension would be a different and new reality

#### Miscellaneous Model

These would be information that is needed but does not fit into the different other model or the model it would fit into would not include enough information to warrant a need. This can include things like Publishers or Studios. 
