##  Users

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| id      			| integer		| not null, primary key |
| nickname      	| string		| not null |
| first_name      	| string		| not null |
| last_name 		| string		| 		   |
| email 			| string	    | not null, indexed, unique |
| phone_number 		| integer		|    		|
| home_city_id 		| string	    | not null 	|
| session_token 	| string		|not null, unique |
| password_digest 	| string		|not null |
| created_at 		| datetime      |   		 |
| updated_at 		| datetime      |    		|

* index on email, unique: true
* index on session_token, unique: true
* index on home_city_id, unique: true


##  hosts

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| id      			| integer		| not null, primary key |
| summary      		| text			| 	 |
| intro      		| text			| 	 |
| story 			| text			| 		   |
| talk_topics 		| text	    	|  |
| user_id 			| integer		|  not null, indexed, unique  |
| created_at 		| datetime      |   		 |
| updated_at 		| datetime      |    		|

* index on user_id


##  meetings

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| id      			| integer		| not null, primary key |
| host_id      		| integer		| not null, indexed, unique |
| start_time      	| datetime		| not null	 |
| duration 			| float			| not null, default: 120  |
| digital 			| boolean	    | default: true |
| address 			| string		|   |
| city_id 			| integer		| not null, indexed  |
| notes 			| text			| not null  |
| created_at 		| datetime      |   |
| updated_at 		| datetime      |    |

* index on host_id, unique: true
* index on city_id


##  attendences

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| id      			| integer		| not null, primary key |
| meeting_id      	| integer		| not null, indexed, unique |
| user_id      		| datetime		| not null, indexed |
| created_at 		| datetime      |   |
| updated_at 		| datetime      |    |

* index on meeting_id
* index on user_id

##  cities

| column name        | data type           | constraints  |
| ------------- |:-------------:| -----:|
| id      			| integer		| not null, primary key |
| name      		| integer		| not null|
| city_code      	| string		| not null, indexed, unique |
| timezone      	| string		| not null |
| created_at 		| datetime      |   |
| updated_at 		| datetime      |   |

* index on city_code, unique: true