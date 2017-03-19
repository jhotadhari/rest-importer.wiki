If you want to import the response and save it as WordPress Posts or Users, you need to assign its values to the fields in the wp_posts/wp_postmeta or wp_users/wp_usermeta tables in your database.

The response can be represented as a tree (see bottom). So you have to draw some kind of map for the values to find their way. You can create as many maps as you want. Each map consists of several fields and a replica of the tree structure.

### Fields
* ```Map id``` A unique identifier. Required

.... coming soon



### example response

This is an example of a response tree (Want a real one? Switch to the Import tab, do some test requests and print them as admin notice):
	Array
	(
		[results] => Array
			(
				[lovely_people] => Array
					(
						[0] => Array
							(
								[name] => Aila Starmanova
								[children] => Array
									(
										[0] => Array
											(
												[name] => Treebeard Perez
											)
	
										[1] => Array
											(
												[name] => Staninslav Abdul-Basir Haddad
											)
	
										[2] => Array
											(
												[name] => Fernanda Larsen
											)
	
									)
	
							)
	
						[1] => Array
							(
								[name] => Surendranath Morrison
								[children] => Array
									(
										[0] => Array
											(
												[name] => Nico Hill
											)
	
										[1] => Array
											(
												[name] => Lete Yue Hsu
											)
	
									)
	
							)
	
					)
	
			)
	
	)
