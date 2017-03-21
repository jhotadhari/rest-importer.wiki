## Dynamic naming

Many hooks and filters have dynamic names. The dynamic parts are:
* ```{Request-ID}``` Surprisingly this should be the request id.


## Action Hooks

### ```remp_request_finished_{Request-ID}```
* located in [Remp_Request.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Request.php)
* Fires when a request is finshed, everything importing is done and the request is stored in the log.
* Parameters:
  * ```$args``` Contains: request_id, settings, parameters ...
  * ```$remp_log[$args['id']]``` The log of this request. Containing recent timestamps and custom stuff.


### ```remp_insert_{Request-ID}_finished```
* located in [Remp_Import_post.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Import_post.php) and [Remp_Import_user.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Import_user.php)
* Fires when a Post/User and its meta is created/updated. 
* Parameters:
  * ```$this->request_id``` The request id.
  * ```$obj``` The current entry when looping the response. Its quite raw and contains all the unmapped fields as well!
  * ```$object_id```  The created/updated Post or User ID
  * ```$this->obj_data``` The Post/User data
  * ```$this->obj_meta``` The postmeta or usermeta
* If you want to do something else then just storing values (as raw as they are) into the db, this hook will be very useful.
* Examples [connect with Geo-Mashup plugin and Post to Posts Plugin](https://github.com/jhotadhari/rest-importer/wiki/Example#lets-do-something-advanced-and-use-the-remp_insert_request-id_finished-hook)


## Filter Hooks

### ```remp_request_{Request-ID}_params```
* located in [Remp_Request.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Request.php)
* Filters the request parameters before the request is done.
* Parameters:
  * ```$args['params']``` The parameters. As they were set using the GUI.
  * ```$args``` Contains: request_id, settings, parameters ...
  * ```$last_requests``` The Last requests with this id. Or false if no requests.
  * ```$last_request_time``` Timestamp of the last request with this id. Or false.
* Useful for cron imports. Eg if the parameters have 'from' and 'to' keys with a timestamp value.
  
### ```remp_log_entry_{Request-ID}```
* located in [Remp_Request.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Request.php)
* Filters the stuff (currently empty array) that is stored with the log.
* Parameters:
  * ```$args``` Contains: request_id, settings, parameters ...

### ```remp_log_max_{Request-ID}```
* located in [Remp_Request.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Request.php)
* How many requests (for this id) should be remembered in the log? Default 5.

### ```remp_insert_{Request-ID}_obj_data```
* located in [Remp_Import_post.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Import_post.php) and [Remp_Import_user.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Import_user.php)
* Filters the object data before a post/user is created/updated.
* In case of post: Useful to pass an ID, so an existing post will be overwritten (instead of creating a new one) 

### ```remp_insert_{Request-ID}_obj_meta```
* located in [Remp_Import_post.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Import_post.php) and [Remp_Import_user.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Import_user.php)
* Filters the meta data before a post/user is created/updated.


### Filter the object data and meta data defaults
* located in [Remp_Import.php](https://github.com/jhotadhari/rest-importer/blob/master/src/functions/Remp_Import.php)
* Filters:
  * ```remp_import_obj_defaults```
  * ```remp_import_obj_defaults_{Request-ID}```
  * ```remp_import_obj_meta_defaults```
  * ```remp_import_obj_meta_defaults_{Request-ID}```
* Parameters:
  * ```$this->request_id``` The request id.
* Why? May be you need to set a default author to everything.



