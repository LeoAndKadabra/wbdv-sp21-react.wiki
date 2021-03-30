Welcome to the wbdv-sp21-react wiki!


## Detail Page
 `/details/:imdbId` 

The detail page will be rendered when an user click on a title of a movie in the summary list, or when the user roll a dice. It could also be rendered if user directly query API /detail/:imdbId, though it's not the designed usage.

The detail page will show movie title, movie post, movie brief and movie metadata, such as director, actors and release time. 

## Search Page
`/search/`

`/search/:title`

Provides a UI page to allow users to input the keywords of movies they might be interested in. The App will fetch OMDB APIs to return users a list of movies reflecting the keywords. Along with the movie list, the App will offer users an option to roll dice, which will route users to a random movie detail page.

