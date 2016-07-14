#UML Structure of the Model

![](http://yuml.me/ca1cb4df)

##Starting Database Structures
Right now, at the end of phase two, our database has six models that are used as relations and models for the website and the database. These six models are comics, shows, movies, characters, creators, and teams in the DC Universe. As shown below, there are a lot of overlap between the different models. We will go into detail about each particular model and its structure below.


### Model One: Characters

![](http://yuml.me/ccf4ea2c)

The first model that is in the database is the character model. This model describes a Character, or the role someone is playing in a certain Universe. The Character model can have, but does not have to include the following attributes

*     title 
*     image 
*     universes 
*     gender
*     aliases
*     creators
*     identity
*     real name 
*     debut 
*     affiliation 
*     alignment

Where the primary key would be the characters Title. The characters class has a relationship with the following classes : Characters, Creators, Teams.

For the characters class, the characters has a many to many relationship with itself. This is because each characters could possibly have many relations to other characters while other characters have many relations to that character.

For the Teams and Creators class, this is also the same. Each character could have multiple teams and creators while each Team and Creator could contain multiple characters as well.

### Model Two: Comics

![](http://yuml.me/080414f0)

The second model that is in the database is the comic model. This model describes a Comic, or a cartoon like story written and produced for people to read and enjoy. The Comic model can have, but does not have to include the following attributes

* image
* title
* release date
* locations
* featured characters
* creators

Where the primary key would be the title of the comic. 

Like above, the comics class has a many to many relationship with the following classes
*  Creators
*  Characters

Due the fact that each the relationship between the comics, creators,and characters have shared relationships.

### Model Three: Teams

![](http://yuml.me/58a6a2fa)

The third model that is in the database is the Team model. This model describes a Team, or a group of characters in an reality that combine forces to complete some task(s). The Team model can have, but does not have to include the following attributes

* title
* image
* debut
* identity
* status
* creators
* universes
* team leaders
* enemies

Where the primary key would be the title of the team or the team name.
The teams model/ relation shares a many to many model with creators,teams, characters,with the same reasoning as stated above ( Each team can have multiple characters and creators, and each team can be linked with multiple other teams, and vice versa).

### Model Four: Shows

![](http://yuml.me/1bc1b228)


The fourth model that is in the database is the Shows model. This model describes a Show, or a production on television involving the universe. The Shows model can have, but does not have to include the following attributes

* image
* title
* last air
* running time
* first air date
* creators
* featured characters

Where the primary key would be the title of the show
The show model has a many to many relationship with the characters and creators models, for the reasons stated above ( a show can have multiple of each, and the creators and characters can be in multiple shows)

### Model Five: Movie

![](http://yuml.me/63402631)

The fifth model that is in the database is the Movie model. This model describes a Movie, or a movie that was made about something involving the DC universe. Much like the Show model, The Movie model can have, but does not have to include the following attributes

* image
* title
* release date
* running time
* budget
* creators
* featured characters

Where the primary key is the title. The movie model has a many to many model with creators and characters.


### Model Six: Creators

![](http://yuml.me/d0048ab4)

The sixth model that is in the database is the Creator model. This model describes a Creator, or a person who was involving in the production or making of the five models above. These can range from directors of a movie to an inker of a  single comic book. The creators model can have , but is to limited to the following attributes

* image
* job titles
* gender
* birth date
* first publication
* employers
* title
* creations
Where the creators title would be the primary key. The creator has a one to many relation with Comics and Movies class, because in the current creator only stores the first Comic or Movie it worked on. It also has a many to many relation with characters, as multiple characters can be made by the same creator, and multiple creators can work on the same character

### The Other models

There are four other models that aren't main but are included in the diagram and the database. These are realities, events, misc., and the locations model, that could appear in the attributes of the program.

#### Locations Model

The location model would be the different locations, in real life and in the DC Universe, which the characters or the creators have visited or are from.

#### Events Model

The events model would be descriptions of various events that happened in the DC Universe, such as the big bang or the end of the golden age

#### Realities Model

These would be the different Universes/Planets/Timelines that could occur in the universe. For example, if Flash went to an alternate dimension, then that dimension would be a different and new reality

#### Miscellaneous Model

These would be information that is needed but does not fit into the different other model or the model it would fit into would not include enough information to warrant a need. This can include things like Publishers or Studios. 
