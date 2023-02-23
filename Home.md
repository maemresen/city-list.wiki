**Pre-requisites**
- deployment scripts are based on docker-compose.
- Docker Environment should be installed
- Also, docker-compose is a must

# Quick Start
All the deployment-related files are placed under the deployment (see [deployment](https://github.com/maemresen/city-list/tree/main/deployment)) folder under the repo.

Clone project to your local

To bootstrap app run the following command
```shell
docker-compose -f /path/to/repo/deployment/docker-compose.yml --env-file /path/to/repo/deployment/.env up -d
```
It may take ~4mins minutes to wake-up. \
You could follow the process with the following command
````shell
docker-compose -f /path/to/repo/deployment/docker-compose.yml --env-file /path/to/repo/deployment/.env up -d
````
See more on the following diagram; \
[deployment-life-cycle-v1](https://user-images.githubusercontent.com/17517090/220856416-150cf0d0-12d1-463b-b81d-fb25fa238b4f.png)

After build operation completed, backend module will start populating cities from CSV file (see [cities.csv](https://github.com/maemresen/city-list/blob/main/city-list-api/city-list-rest/src/main/resources/data/cities.csv)). \
Meanwhile, you can start using application.

You can check running containers. It should be similar to something following; \
![ss-docker-ps](https://user-images.githubusercontent.com/17517090/220855102-e1ed7b15-d777-4c87-99fd-5024f89fd57c.png)

Open browser and open http://localhost:4000/sign-in
![ss-sign-in](https://user-images.githubusercontent.com/17517090/220855179-f422f714-4de3-4da3-8cc2-a0a9d8ed250b.png)

After sign in you will be redirected to home page
As you can see on the screenshot at app bar, full name and role of the user are visible. \
For example in this screenshot, our user's full name is **EDIT USER** and it has **ROLE_ALLOW_EDIT**
![ss-home](https://user-images.githubusercontent.com/17517090/220855598-1d716edf-d851-49f3-81a8-98cd39892fe4.png)

# Listing Cities
To list cities navigate to /cities path. A page on the following screenshot will be shown to the user \
From top-left of the table, cities may search with name and \
by clicking **Edit**, user will be redirected to edit City screen
![ss-cities](https://user-images.githubusercontent.com/17517090/220855467-936856ba-9da1-46e0-b21a-404acd993c09.png)


# Editing Cities
If the city has photo; name and photo of the city will shown to the user as follows; \
By updating name field and clicking **Save** button, city name updated. \
![ss-edit-with-photo](https://user-images.githubusercontent.com/17517090/220855295-c9253882-9ce6-417a-bdaa-c94078d36dbe.png)

By clicking **Delete Photo** photo of the city will be deleted. \
After selecting file with file picker, by clicking **Upload Photo** button \ 
photo for the city will be saved and related with city. \
and screen will become similar to the previous screen shot
![ss-edit-without-photo](https://user-images.githubusercontent.com/17517090/220855317-89b08734-c37a-4952-91d2-dbc865206366.png)


## IMPORTANT NOTE 1
Environment variables at .env (see [.env](https://github.com/maemresen/city-list/blob/main/deployment/.env)) are important. Host and Port values for backend and front-end modules are stored at this variable.

## IMPORTANT NOTE 2
If you change the values then you the see the affects of your change you shuld build images by running the following command
````bash
 docker-compose -f /path/to/repo/deployment/docker-compose.yml build --no-cache
````
