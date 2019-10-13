## Populating the Database:
* Records are created/maintained in [Airtable](https://airtable.com/) and loaded into the application's Postgres database using the [Airtable API](https://airtable.com/api).
* That code can be found here: lib/tasks/airtable_import.rake
* Your authorization token should be stored in a .env file; ex: AIRTABLE_TOKEN = "Bearer key"
* To load the records:
  * rake db:load_collaborators
  * rake db:load_locations
  * rake db:load_images