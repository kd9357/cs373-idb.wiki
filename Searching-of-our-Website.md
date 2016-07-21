# Front End
The ever-present navbar has access to a search bar, allowing users to search through the entirety of the database at a moment's notice. A user can search for any of the models, and will the resulting page will show a paginated table with all relevant results, showing the image, name, and category of each instance. The table itself is sortable, but in the event of a multi-worded search term it will show AND search results first, followed by OR results.

We use angularJS to inject the search results into the table, allowing it to be displayed in an organized fashion. The same tools was used to display the list of characters, teams, and other models.

# Back End
We are utilizing [SQLAlchemy-Searchable](https://sqlalchemy-searchable.readthedocs.io/en/latest/index.html) to implement our search functionality. This module required us to add a TSVector type to models.py under the column search_vector, and add triggers to our relations. The triggers run as the database is updated and splits the information into tokens so that it is easily searched and indexed inside of the database. Unfortunately, arrays can not be searched with the SQLAlchemy framework, and so things like different aliases, lists of creators, and so on cannot be searched for. However, all of the other attributes can be queried for, and filtered to find the match that you want. The search returns the entire row of where the search is queried.



# And/Or Search

As of now, the page itself does display both "and" and "or". But, you can establish in the search parameters if you want "and" or "or" by putting "", "and" or "or" in the words.

For example, if you search bruce wayne, you will get and on bruce and wayne, and the or on bruce or wayne on the same page. If you search bruce or wayne, you will get the or result and the or result as well. 



That is how our search works.