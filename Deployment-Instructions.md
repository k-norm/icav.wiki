# App Deployment
Our app is hosted on [https://saffron-site.socs.uoguelph.ca/](https://saffron-site.socs.uoguelph.ca/)
## Basic deployment
1. ssh to the socs Linux server: `ssh socs@saffron.linux.socs.uoguelph.ca` and use the password provided on moodle.
1. Navigate to the project directory: `cd icav`.
1. Use `sudo docker compose down` to stop any currently running containers. Use `sudo docker compose down --volumes` to reset the database as well.
1. If deploying new code use `git pull origin main` to pull from the main branch.
1. Build the containers with `sudo docker compose up`.
1. Verify deployment by visiting the website.

## 