Patchwork is a framework to add a suite of plug-ins to a Mastodon server, creating layers between the underlying plumbing of Mastodon and the frontend app used by a user to access it (usually also Mastodon).

Before running Patchwork, please ensure you have set up a Mastodon server and it is running properly.

[You can find the instructions to set up a Mastodon server here.](https://docs.joinmastodon.org/admin/install/)

Patchwork begins with the Dashboard. 

Once your Mastodon server is up and running, please begin with this repository to set up the Patchwork Dashboard. 

This is the core of Patchwork’s frame, introducing new features itself to make your server more powerful, and allowing you to install additional Patchwork plug-ins with ease. 

# Dashboard installation guide

Please follow the simple steps below to install Patchwork Dashboard:


1. Clone this repository (Patchwork Dashboard) in your server:

`git clone`

`git@github.com:patchwork-hub/patchwork_dashboard.git`

2. Create .env file by copying the .env.sample file:

`$ cp .env.sample .env`

3. Modify following environment variables:

`RAILS_ENV=production`

4. Connect with your mastodon server's redis

`REDIS_HOST=localhost`

`REDIS_PORT=6379`

5. PostgreSQL - Connect with your mastodon instance's database

`DB_HOST=your_db_host`

`DB_NAME=your_mastodon_instance_db`

`DB_USER=your_db_username`

`DB_PASS=your_db_password`

`DB_PORT=5432`

4. Run the docker commands below to build the docker image and run the containers:

`$ docker-compose build`

`$ docker-compose up -d`

5. Get inside the docker container to feed necessary data to database:

`$ docker exec -it patchwork-dashboard bash`

6. Once your are inside the docker container, run below command to feed the data:

`$ RAILS_ENV=production bundle exec rake db:seed`

7. The container is open to port 3001 and you can access the application with ServerIP:3001.

8. To login to the dashboard, use your Mastodon instance's admin account.


Once set up, your Patchwork Dashboard can then be configured through the frontend application. 

# Install gems

Next, expand your server's capabilities by installing plug-ins. 

Choose from this list:
* [Content filters](https://github.com/patchwork-hub/content_filters/blob/main/README.md)