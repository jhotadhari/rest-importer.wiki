
# Basic example:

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


# Let's view the metadata

Ok, we have imported meta data, but we can't see anything. Therefore we will add a very simple meta box to the post edit screen.
A very simple one, just with some text input for each string value.

> We will use [CMB2](https://cmb2.io/) because it's so easy ( and integrated in the REST Importer Plugin )

Put the following into you themes functions.php or in plugin ...
```
// Let's display the imported meta.
// Add a metabox to the post edit screen with a text input field for each meta
// We will use CMB2 (https://cmb2.io/) because it's so easy ( and integrated in the REST Importer Plugin )
function test_contries_meta_box() {
	
	$prefix = 'con_'; // same prefix we used in the value map
	
	$cmb = new_cmb2_box( array(
		'id'			=> $prefix . 'options',
		'title'			=> __( 'Contries Meta', 'test' ),
		'object_types'	=> array( 'post' ),
		'context'		=> 'normal', //  'normal', 'advanced', or 'side'
		'priority'		=> 'default',
		'show_names'	=> true,
	) );
	
	$metas = array(
		'capital',
		'population',
		'lat',
		'lng',
		'area',
		//'borders',	// that's not a string value and out of the scope of this tutorial
		//'languages',	// that's not a string value and out of the scope of this tutorial
		'flag',
	);
	
	//add a text input field for each meta
	foreach ( $metas as $meta ){
		$cmb->add_field( array(
			'name' => $meta,
			'id' => $prefix . $meta,
			'type' => 'text',
		) );	
	}

}
add_action( 'cmb2_admin_init', 'test_contries_meta_box' );
```
