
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
A totally simple one, just with some text input for each string value.

> We will use [CMB2](https://cmb2.io/) because it's so easy ( and integrated in the REST Importer Plugin )

Put the following into you themes functions.php or in plugin ...
```php
// Let's display the imported meta.
// Add a metabox to the post edit screen with a text input field for each meta
// We will use CMB2 (https://cmb2.io/) because it's so easy ( and integrated in the REST Importer Plugin )
function test_countries_meta_box() {
	
	$prefix = 'con_'; // same prefix we used in the value map
	
	$cmb = new_cmb2_box( array(
		'id'			=> $prefix . 'options',
		'title'			=> __( 'Countries Meta', 'test' ),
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
add_action( 'cmb2_admin_init', 'test_countries_meta_box' );
```


# Let's do something advanced and use the ```remp_insert_{Request-ID}_finished``` hook

> Read more about REST Importers [actions and filters](https://github.com/jhotadhari/rest-importer/wiki/Actions-and-filters)

We will use the following Plugins, I really like them: 
* **[Posts 2 Posts](http://wordpress.org/plugins/posts-to-posts/)** Efficient many-to-many connections between posts, pages, custom post types, users.
* **[Geo Mashup](https://wordpress.org/plugins/geo-mashup/)** Make WordPress into a GeoCMS.

We will use the same importing settings and everything else same same as in the basic example. But we will add some code to get two tasks done:
1. Add a Geo-Mashup-Location for each created post.
2. Relate neighboring countries to each other

### 1. Add a Geo-Mashup-Location for each created post.
```php
// when importer finished to insert a single entry,
// add a GeoMashup location to the post
function test_countries_add_location( $request_id, $obj, $post_id, $obj_data, $obj_meta ) {	
	
	$location = array();
	
	// we can get the location from the $obj_meta, because we did that mapping stuff
	// $location['lat'] = trim( $obj_meta['con_lat'] );
	// $location['lng'] = trim( $obj_meta['con_lng'] );
	// but we can access the $obj itself. it contains everything. so we don't need save the raw values as meta, and don't need that mapping stuff
	// same same in this case
	$location['lat'] = trim( $obj['latlng'][0] );
	$location['lng'] = trim( $obj['latlng'][1] );
	
	// add the location to the post
	// method documented here: http://code.cyberhobo.net/phpdoc/geo-mashup-1.8/classes/GeoMashupDB.html#method_set_object_location
	// this method will create the location and will care about the relations. If it fails, it will return an error.
	$error = GeoMashupDB::set_object_location( 'post', $post_id, $location, false );
	if ( is_wp_error( $error ) ) {
		// if error, print the error to the admin notices and send it to the log
		new Remp_Admin_Notice( $error->get_error_messages(), true , true );
		return false;
	}
    
}
add_action( 'remp_insert_countires-import_finished', 'test_countries_add_location', 10 ,5 );
```

### 2. Relate neighboring countries to each other
We need to create the connection at first. And then we can in our importer function.


```php
// Let's use the Posts 2 Posts Plugin to relate posts to posts (https://github.com/scribu/wp-posts-to-posts)
// register p2p connection (https://github.com/scribu/wp-posts-to-posts/wiki/Basic-usage)
function test_connection_types() {
	
    p2p_register_connection_type( array(
        'name' => 'post_to_posts',
        'from' => 'post',
        'to' => 'post',
        'reciprocal' => true	// https://github.com/scribu/wp-posts-to-posts/wiki/Reciprocal-connections
    ) );
    
}
// since p2p v1.4 connection types should be registered on 'p2p_init' hook. But that fires to late, so we hook it on 'init' ... this may cause problems, inshallah
add_action( 'init', 'test_connection_types' );




// when importer finished to insert a single entry,
// relate neighboring countries
function test_countries_connect( $request_id, $obj, $post_id, $obj_data, $obj_meta ) {
	
	// our current countries alpha3Code
	$alpha3Code = $obj['alpha3Code'];
	
	// get ALL posts that have our current $alpha3Code stored in the 'con_borders' meta key
	$neighbors = get_posts( array(
		'post_type' => 'post',
		// array are stored serialized in db, so we compare with 'LIKE' to search the stored string 'con_borders' for our current $alpha3Code
		'meta_query' => array(
			array(
				'key' => 'con_borders',
				'value' => $alpha3Code,
				'compare' => 'LIKE'
			)
		),
		'fields' => 'ids', // optional, we don't need more than the id
	));
	
	// if no neighbors, get out of here
	if ( empty($neighbors) ) return;
	
	// create connection for each neighbor
	foreach ( $neighbors as $neighbor ) {
		
		// if connection exists already exist, continue with next neighbor
		// https://github.com/scribu/wp-posts-to-posts/wiki/Checking-specific-connections
		$p2p_id = p2p_type( 'post_to_posts' )->get_p2p_id( $post_id, $neighbor );
		if ( $p2p_id ) continue;
		
		// create connection
		// https://github.com/scribu/wp-posts-to-posts/wiki/Creating-connections-programmatically
		p2p_type( 'post_to_posts' )->connect(
			$post_id,									// $from	- post/user object or ID
			$neighbor,									// $to		- post/user object or ID
			array( 'date' => current_time('mysql') )	// connection meta data
		);
		
	}

}
add_action( 'remp_insert_countires-import_finished', 'test_countries_connect', 10 ,5 );
```
### The Result
Edit a post and you will see:
* The 'Countries' metabox containing all the sting-value meta data (that was imported with the mapping).
* The 'Location' metabox added by the Geo-Mashup Plugin. With a marker pointing to the country location.
* The 'Connected Posts' metabox added by p2p Plugin. With a connection to all neighboring countries.

![Post Edit Screen](https://github.com/jhotadhari/rest-importer/blob/master/wiki/images/06_post_edit_advanced.png)