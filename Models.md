#UML Structure of the Model

![](http://yuml.me/cde13a20.png)

##Staring Database Model
Right now, as shown above, this model have a lot of overlapping between different structures, such as characters and movies, as certain movies have certain characters, etc. 
If any main structure had to be the main structure for the relationships in this database, it would have to be Creators, as most different types , such as Character or Movie, will have a Creator and as a result the two categories will be linked. But, our database has the characteristic that many of the models will rely and feed off of each other. For example, A creator will create Characters, which will appear in Comics, which take place in certain locations, which Teams live at that location, etc. This provides an interconnected model so that you could branch off the original item you were on in the database and reach others because they are connected by an attribute. But, not all models will have relationships with each other so this is not always possible. I will go over the different models below.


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

Like above, the Team Model has a one to many relationship with Creator, as only one person can create the team, but that person can create multiple teams. All other relationships would be many to many relationships, as each Team can have multiple locations and characters and each location/character can have multiple teams.

### Model Four: Shows