# App Deployment
Our app is hosted at [https://saffron-site.socs.uoguelph.ca/](https://saffron-site.socs.uoguelph.ca/)
## Basic deployment
1. ssh to the socs Linux server: `ssh socs@saffron.linux.socs.uoguelph.ca` and use the password provided on moodle.
1. Navigate to the project directory: `cd icav`.
1. Use `sudo docker compose down` to stop any currently running containers. 
1. If deploying new code use `git pull origin main` to pull from the main branch. Code should only be pulled from the main branch.
1. Build the containers with `sudo docker compose up --build`.
1. Verify deployment by visiting the website.

## More info
- If changes have been made to the database structure it must be reset. Use `sudo docker volume rm icav_db_data` to remove the database or `sudo docker compose down --volumes` to stop all containers and remove the database.
- To check how much space docker is using: `sudo docker system df`.
- To completely rebuild an image without the cache use `sudo docker build --no-cache`. This can help to debug build problems and updates dependencies.