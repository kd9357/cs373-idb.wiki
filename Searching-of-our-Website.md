# Front End
The ever-present navbar has access to a search bar, allowing users to search through the entirety of the database at a moment's notice. A user can search for any of the models, and will the resulting page will show a paginated table with all relevant results, showing the image, name, and category of each instance. The table itself is sortable, but in the event of a multi-worded search term it will show AND search results first, followed by OR results.

We use angularJS to inject the search results into the table, allowing it to be displayed in an organized fashion. The same tools was used to display the list of characters, teams, and other models.

# Back End
We are utilizing [SQLAlchemy-Searchable](https://sqlalchemy-searchable.readthedocs.io/en/latest/index.html) to implement our search functionality. This plugin required us to add a TSVector type to models.py, and add triggers to our relations. Unfortunately, arrays can not be searchable easily, and so things like different aliases, lists of creators, and so on cannot be searched for. However, all of the other attributes can be queried for, and 