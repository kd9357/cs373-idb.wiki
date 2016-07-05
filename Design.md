#Phase One Restful API

As of this moment, our group has not set up the Restful API, but we have documented on how the API will work in the future and set up the template on Apiary to document this

#How the API will work

As of now, we have set up the structure so that there are two types of API calls you could make in the future to our database, `GET [https://dcdatabase.me/api/{category}](https://dcdatabase.me/api/{category})` and ` GET [https://dcdatabase.me/api/{category}/{name}](https://dcdatabase.me/api/{category}/{name})`, with the second link being the direct link to the website. When you call these directly, you will get back a json dictionary object that contains the relevant information that was requested.

For now, the categories that you could choose from on the website are Creators, Movies, Shows, Comics, Characters, and Teams, while the name would be the specific name for a character

#First example Call
For the first example, this API call when responded will return the information about all articles or items in that specific category you have specified. Suppose that you wanted to get all of the characters that are currently displayed on the site, you would call  `GET [https://dcdatabase.me/api/characters](https://dcdatabase.me/api/characters)` and as a response you would receive back a json object that looks like this, for example
 `[`
            `{`
                `"name": "Bruce Wayne",`
                `"alias": "Batman",`
                `"image": "",`
                `"alignment": "Good",`
                `"affiliation": 6,`
                `"creators": 2`
            `},`
            
            `{`
                `"name": "Clark Joseph Kent",`
                `"alias": "Superman",`
                `"image": "",`
                `"alignment": "Good",`
                `"affiliation": 6,`
                `"creators": 2`
            `},`
            
            `{`
                `"name": "Diana of Themyscira",`
                `"alias": "Wonder Woman",`
                `"image": "",`
                `"alignment": "Good",`
                `"affiliation": 1,`
                `"creators": 2`
            `}`
        `]`
, where inside the json object is detailed information about each character inside of the database. The characters that are shown above are the same as those used in the static website we created for phase one.

#Second example call
The second type of call is very similar to the first, except that this time you are getting detailed information about one item in a specific category, such as a certain character or certain movie. Suppose that you want to return all of the information about the creator Zach Snyder, you would use `GET [https://dcdatabase.me/api/creators/Zach_Synder](https://dcdatabase.me/api/creators/Zach_Synder)` and you would be back a json object with a single dictionary inside, that containing the information about Zach Synder (if it exists). It can be shown below
` {`
                `"name": "Bob Kane",`
                `"occupation": "Writer",`
                `"birth_year": "October 24, 1915",`
                `"birth_place": "New York City, New York, United States of America",`
                `"creations": 8`
                `"first_publication": "New Adventure Comics Vol 1 26"`
            `}`

#Bad Call
If you attempt to get something does not exist or have incorrectly attempted to call this , you will likely receive a 404 error or an empty json object that will signal that the call you have made is not correct.

#Final Summary

As of now this is what our API will look like in the future, and more specific information about call and error handling will be provided in the future when implemented fully.