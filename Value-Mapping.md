If you want to import the response and save it as WordPress Posts or Users, you need to assign its values to the fields in the wp_posts/wp_postmeta or wp_users/wp_usermeta tables in your database.

The response can be represented as a tree (see bottom). So you have to draw some kind of map for the values to find their way. You can create as many maps as you want. Each map consists of several fields and a replica of the tree structure.

### Fields
* **Map id** ```*Required``` A unique identifier.
* **WP Object Type** ```*Required``` Save the response as WordPress Posts or Users.
* If Object Type Post
  * **Post type** ```*Required``` Choose from the list of available post types
  * **Post status** ```*Required``` Choose from the list of available post statuses
  * **Post title** A default post title. This may be overwritten by the mapping tree.
* If Object Type User
  * **User Role** ```*Required``` Choose from the list of available User Roles
  * **If user exists** ```*Required```
* **Define Root** Where to start traversing the response tree? Seperator (without quotes): "=>"
  * If you need to skip some levels of the tree.
  * If empty, the root will be the actual root of the response.
  * Example (tree at the bottom) to loop lovely_people (without quotes): "results=>lovely_people"
  * Example (tree at the bottom to loop Aila Starmanova children (without quotes): "results=>lovely_people=>0=>children"
* **Mapping Tree** ```*Required``` The actual map representing the response
  * Rebuild the response structure and assign the nodes as values (string|array) to WordPress objects and meta.
  * Right click on the fileds and nodes to edit.
  * First column: Should the value be saved with the object (eg Post, wp_posts table) or as meta (eg Post-meta, wp_postmeta)?
  * Second column: The option key. If first column is Object, only some keys are valid.
  * Third column: This column represents the response. The root node represents the defined root. The nodes are not unique (eg user: assign a node "name" as user_nicename, display_name and first_name)
  * If the first two columns have entries and the value represented by the node exists in the response, the value will be saved to the db. The value can be a string or an array.  


### example response

This is an example of a response tree (Want a real one? Switch to the Import tab, do some test requests and print them as admin notice):
```Array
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

)```