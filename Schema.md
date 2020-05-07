##  **`users`**

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| `id`      			| integer		| not null, primary key |
| `first_name`      	| string		| not null |
| `last_name` 		| string		| 		   |
| `email` 			| string	    | not null, indexed, unique |
| `phone_number` 		| string		|    		|
| `home_city_id` 		| integer	    | not null 	|
| `session_token` 	| string		|not null, unique |
| `password_digest` 	| string		|not null |
| `created_at` 		| datetime      |   		 |
| `updated_at` 		| datetime      |    		|

* index on `email`, unique: true
* index on `session_token`, unique: true
* index on `home_city_id`, unique: true
* `home_city_id` references `cities`

##  **`organizers`**

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| `id`      			| integer		| not null, primary key |
| `intro`      		| text			| not null	 |
| `summary`      		| text			| 	 |
| `story` 			| text			| 		   |
| `user_id` 			| integer		|  not null, indexed, unique  |
| `created_at` 		| datetime      |   		 |
| `updated_at` 		| datetime      |    		|

* index on `user_id`
* `user_id` references `users`


## **`groups`**
| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| `id`      			| integer		| not null, primary key |
| `organizer_id`      		| integer		| not null, indexed |
| `title` 			| string		| not null  |
| `about` 			| text		        |  not null |
| `city_id` 			| integer		| not null, indexed  |

* index on `organizer_id`
* index on `city_id`
* `organizer_id` references `organizers`
* `city_id` references `cities`

##  **`events`**

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| `id`      			| integer		| not null, primary key |
| `group_id`      		| integer		| not null, indexed, unique |
| `organizer_id`      		| integer		| |
| `start_time`      	        | datetime		| not null	 |
| `duration` 			| float			| not null, default: 120  |
| `max_capacity` 		        | integer		| 	  |
| `digital` 		 	| boolean	        | default: true |
| `address` 			| string		|   |
| `city_id` 			| integer		| not null, indexed  |
| `title` 			| string		| not null  |
| `details` 			| text			| not null  |
| `created_at` 		        | datetime      |   |
| `updated_at` 		        | datetime      |    |

* index on `group_id`, unique: true
* index on `city_id`
* `group_id` references `groups`
* `city_id` references `cities`

##  **`memberships`**

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| `id`      			| integer		| not null, primary key |
| `group_id`      	| integer		| not null, indexed, unique |
| `user_id`      		| integer		| not null, indexed |
| `created_at` 		| datetime      |   |
| `updated_at` 		| datetime      |    |

* index on [`group_id`, `user_id`] unique: true
* index on `user_id`
* `group_id` references `groups`
* `user_id` references `users`

##  **`attendances`**

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| `id`      			| integer		| not null, primary key |
| `event_id`      	| integer		| not null, indexed, unique |
| `user_id`      		| integer		| not null, indexed |
| `created_at` 		| datetime      |   |
| `updated_at` 		| datetime      |    |

* index on `event_id`
* index on `user_id`
* `event_id` references `events`
* `user_id` references `users`

##  **`cities`**

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| `id`      			| integer		| not null, primary key |
| `name`      		| string		| not null|
| `city_code`      	| string		| not null, indexed, unique |
| `timezone`      	| string		| not null |
| `created_at` 		| datetime      |   |
| `updated_at` 		| datetime      |   |

* index on `city_code`, unique: true