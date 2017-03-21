
## Basic example:

We will use the [restcountries](https://restcountries.eu/) API and search by region to get information about countries.
We will import all asian countries as posts.

> Make a backup of your database! In case you import to much trash to wrong places and assign the values to wrong fields. 

1. **Tools** -> **REST Importer** -> **Sources**, add a source, name it 'countries' and save.

![Add a source](https://github.com/jhotadhari/rest-importer/blob/master/wiki/images/01_add_source.png)

2. We need to know how the response looks like: Switch to tab **Requests & Import**, add a request, choose the our new created 'countries', select ```Print as admin notice``` (or ```Print to debug log``` if WP_DEBUG enabled) and push the ```Request/Import``` button. On success, you'll see the response as some kind of tree structure.

3. Before we store the response to the database, we need to assign its values to the fields in the wp_posts/wp_postmeta or wp_users/wp_usermeta tables in the database. Switch to tab **[Value Mapping](https://github.com/jhotadhari/rest-importer/wiki/Value-Mapping)** add a "Map", name it eg 'countries-map' and customize it.

![Mapping](https://github.com/jhotadhari/rest-importer/blob/master/wiki/images/03_mapping.png)

4. Switch back to tab **Requests & Import**, edit the request and select ```Save response``` and select our created 'countries-map'.
![Request/Import Save](https://github.com/jhotadhari/rest-importer/blob/master/wiki/images/04_request_import_save.png)

5. Hurray, let's go to the posts.

![All Posts](https://github.com/jhotadhari/rest-importer/blob/master/wiki/images/05_all_posts.png)



