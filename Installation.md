# Quickstart
The docker images will take care of required packages
1. [Install Docker](https://docs.docker.com/docker-for-mac/install/)
2. `git clone https://github.com/teelau/shopify-developer-challenge.git`
3. run `docker-compose up` (the first time you run this may take a minute or two to pull the container images)

The shop will initially be empty, use the [create products](https://github.com/teelau/shopify-developer-challenge/wiki/API-Documentation#create-products) endpoint to add products.

# Development
All requirements for running and developing the project locally with Docker and development tools
1. [Install Docker](https://docs.docker.com/docker-for-mac/install/)
2. [Install Python 2.7](https://www.python.org/download/releases/2.7/)
3. [Install MySQL Workbench](https://dev.mysql.com/downloads/workbench/)
4. run `docker-compose up`

The project app will run on `localhost:5000` by default

The project database will run on `localhost:3306` by default

API endpoints can be tested with `curl` command or Postman (or your API development tool of choice) 
Refer to the [documentation](https://github.com/teelau/shopify-developer-challenge/wiki/API-Documentation) for details