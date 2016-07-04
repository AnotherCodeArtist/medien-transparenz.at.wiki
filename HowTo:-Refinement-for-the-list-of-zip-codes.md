# Refinement for the list of zip codes
## What we need
* [OpenRefine](http://openrefine.org/)
* Updated list of zip codes from [Österreichische Post](https://www.post.at/geschaeftlich_werben_produkte_und_services_adressen_postlexikon.php)

## Why refinement?
The main reason is, that it is handy to have the full name of the federal state available. In the list only the abbreviation is saved. Another advantage is, that we do not need every information from the list for our purpose. Therefore the unnecessary information can be deleted in a refined version of the list. As a result the upload of the information gets faster. OpenRefine allows us to save the refinement-steps, so the steps can be done automatically in the future.


## Steps in OpenRefine
1. Create a project in OpenRefine
2. Remove columns: Ort, gültig ab, gültig bis, NamePLZTyp, intern_extern, adressierbar, Postfach (Edit column - Remove this column). The list has now two columns. The first column is the zip code, the second column is the abbreviation of the federal state.
3. Click edit within the cell of an abbreviation and replace it by the full name of the federal state in English (or ISO-code ([#54](https://github.com/AnotherCodeArtist/medien-transparenz.at/issues/54)))  Do not forget to apply the change to all identical cells. See the table for matching abbreviation with federal state. It is also possible to use a text facet and rename each state.
4. Export the list as csv. 

| Abbreviation | Federal state | ISO-code (see [#54](https://github.com/AnotherCodeArtist/medien-transparenz.at/issues/54)) |
|--------------|---------------|--------------------|
| B            | Burgenland    | AT-1               |
| K            | Carinthia     | AT-2               |
| N            | Lower Austria | AT-3               |
| O            | Upper Austria | AT-4               |
| Sa           | Salzburg      | AT-5               |
| St           | Styria        | AT-6               |
| T            | Tyrol         | AT-7               |
| V            | Vorarlberg    | AT-8               |
| W            | Vienna        | AT-9               |

## Missing zip-codes
The following zip-codes are missing and have to be added to the list manually. 

| zip-code | Federal state | ISO-code |
|----------|---------------|----------|
| 1014     | Vienna        | AT-9     |
| 6903     | Vorarlberg    | AT-8     |
| 9506     | Carinthia     | AT-2     |
| 2323     | Lower Austria | AT-3     |