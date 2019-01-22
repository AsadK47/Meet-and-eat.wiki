This is a list of the important commands that we have learnt during the process in no particular order. They will be included in the README.md at the end.

- bundle install
- rails db:setup
- rails db:migrate
- travis encrypt $(heroku auth:token) --add deploy.api_key

If Heroku is acting up and doesn't migrate the databases correctly, which can be checked by running

```
heroku pg:psql
\dt
```
then simply run the following command to migrate the database from the schema into Heroku

```
heroku run rake db:migrate
```
---------------------------------------------------------------------------------------------------------------------------
Alternative options for Heroku:

If you realise that the database on heroku is empty and want to push your local one to the front, then run the following commands below
```
Heroku pg:reset
heroku pg:push name_of_database_to_be_pushed DATABASE_URL
```
