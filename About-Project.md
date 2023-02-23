# Motivation
The main motivation of this project is listing and editing cities in the world.

# Bootstrap
To bootstrap project on your local easily with docker-compose [Quick Start](https://github.com/maemresen/city-list/wiki) \ could be checked 

After bootstrap;
* UI will be accessible from http://localhost:4000 (**if you use default values**)
* API documentation will be accessible from http://localhost:4080/api/swagger-ui/index.html
* Also with with default values there will be download folder created on your host machine under [Quick Start](https://github.com/maemresen/city-list/wiki) \
  And all uploaded files will be stored under this folder.


# System User & Roles
There are three role exists on the system.

## Roles
| Role Name       	| Permission                                                     	|
|-----------------	|----------------------------------------------------------------	|
| ROLE_ADMIN      	| only allowed to see home page                                  	|
| ROLE_ALLOW_EDIT 	| allowed to see all pages, and editing cities                   	|
| ROLE_READ_ONLY  	| allowed to see all pages but **not allowed** to editing cities 	|

## Users
| Username 	| Password 	| Role            	|
|----------	|----------	|-----------------	|
| admin    	| admin    	| ROLE_ADMIN      	|
| edit     	| admin    	| ROLE_ALLOW_EDIT 	|
| read     	| admin    	| ROLE_READ_ONLY  	|
