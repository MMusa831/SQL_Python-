# Netflix cleaning data and analysis 

 
 ## Description
   
   This project show how to connect a Python application to a MySQL database using SQLAlchemy.
   It also uses Pandas to retrieve, manipulate and analyse data stored in the database.
   The data use in this project downloded from kaggle.com

 ## Features


  - Connect Python to MySQL.

  - Manage database connections with SQLAlchemy.

  - Execute SQL queries.

  - Retrieve database records.

  - Display SQL data using Pandas DataFrames.

  - Cleaning the data before the analusis

  - Perform basic data analysis.


 ## Technologies

 - Python 3

 - MySQL

 - SQLAlchemy

 - PyMySQL

 - Pandas

 - Jupyter notebook

 - Visual Studio Code


## Create and activate a virtual environment


- python3 -m venv .venv

- Linux / macOS:

  source .venv/bin/activate

- Windows:

  .venv\Scripts\activate



## Database Configuration

Create a MySQL database:

CREATE DATABASE netflix_db;

Configure your database credentials in the .env file:
```
from dotenv import load_dotenv
import os

load_dotenv()

DB_HOST=localhost\
DB_PORT=3306\
DB_NAME=python_project\
DB_USER=python_user\
DB_PASSWORD=your_password
```

## Connecting data base
```
connection_url = f"mysql+pymysql://{db_user}:{db_password}@{host}:{port}/{db_name}"
engine = sa.create_engine(connection_url)

```
## connection test

```try:
     with engine.connect() as connection:
         print("Connection to the database was successful!")
except Exception as e:
       print(f"An error occurred while connecting to the database: {e}")
```
## Insert the into MySQL database
```
try:
    df.to_sql('netflix_data', con=engine, if_exists='replace', index=False)
    print("Data inserted successfully into the database.")
except Exception as e:
    print(f"An error occurred while inserting data into the database: {e}") 
```

## Data analysis

    import pandas as pd

    df = pd.read_csv('netflix.csv')
    df.head(3)




