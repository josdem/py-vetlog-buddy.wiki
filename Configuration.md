In order to run this application in your local computer:

- Install MySQL 8.0.37 or above
- Create a vetlog database with valid username and password, you can see an example [here](https://github.com/josdem/py-vetlog-analyzer/blob/main/.github/workflows/main.yml#L37-L59)
- Export these values, in a Mac/Linux system:
  - `export VETLOG_USER=${YOUR_DB_USER}`
  - `export VETLOG_PASSWORD=${YOUR_DB_PASSWORD}`
  - `export DATABASE=vetlog`
  - `export HOST=localhost`
  - `export FACTOR=0.5`

For Windows users:
  - Set your database credentials in the [.env file](https://github.com/josdem/py-vetlog-analyzer/blob/main/.env)