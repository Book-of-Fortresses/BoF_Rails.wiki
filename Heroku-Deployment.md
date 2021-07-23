Book of Fortresses is deployed using Heroku. 

Precompile Assets and commit to GitHub if there are CSS/JS changes:
 `bundle exec rake assets:precompile`

To reload the database from AirTable:

Reset the database:
* Step 1: `heroku restart --app bookoffortresses`
* Step 2: `heroku pg:reset DATABASE --app bookoffortresses` (no need to change the DATABASE)
* Step 3: `heroku pg:psql --app bookoffortresses`
* Step 4: `create extension postgis;`
* Step 5: `heroku run rake db:migrate --app bookoffortresses`
* Step 6: `heroku run rake db:load_collaborators --app bookoffortresses`
* Step 7: `heroku run rake db:load_locations --app bookoffortresses`
* Step 8: `heroku run rake db:load_images --app bookoffortresses`
* Step 9: `heroku run rake db:load_events --app bookoffortresses`

To run these commands for the development branch:
- add  --app bookoffortresses-development to the end of heroku commands.
Example: `heroku pg:reset DATABASE --app bookoffortresses-development`