# ChatDB

ChatDB is a command-line tool for exploring CSV datasets in MySQL and MongoDB. It can upload CSV files to either database, inspect available tables or collections, preview data, and generate and execute sample SQL or MongoDB aggregation queries.

## Features

- Upload CSV files to MySQL or MongoDB
- Explore and switch between SQL tables and MongoDB collections
- Preview column names and sample rows
- Generate random example SQL queries for numeric and categorical columns
- Generate MongoDB aggregation pipelines and execute them against the selected collection
- Configure database connections through environment variables

## Project Structure

```text
ChatDB/
├── chatdb/
│   ├── chatdb.py
│   └── data/
│       ├── mongo/
│       │   ├── cars.csv
│       │   ├── hbo.csv
│       │   └── Original_data_with_more_rows.csv
│       └── sql/
│           ├── books.csv
│           ├── coffee.csv
│           └── videogames.csv
├── requirements.txt
└── README.md
```

## Requirements

- Python 3
- A running MySQL server
- A running MongoDB server
- Python packages:
  - `mysql-connector-python`
  - `pandas`
  - `pymongo`
  - `SQLAlchemy`
  - `python-dotenv`

## Installation

1. Clone the repository:

```bash
git clone https://github.com/andrewbae1/ChatDB.git
cd ChatDB
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

## Database Setup

Start MySQL and MongoDB locally, or provide connection details for existing instances.

ChatDB loads configuration from a `.env` file or the process environment.

### MySQL environment variables

| Variable | Default | Description |
|---|---|---|
| `MYSQL_HOST` | `localhost` | MySQL server host |
| `MYSQL_USER` | `root` | MySQL username |
| `MYSQL_PASSWORD` | empty | MySQL password |
| `MYSQL_DATABASE` | `chatdbsql` | Database name |

### MongoDB environment variables

| Variable | Default | Description |
|---|---|---|
| `MONGODB_URI` | `mongodb://localhost:27017` | MongoDB connection URI |
| `MONGODB_DATABASE` | `chatdbmongo` | MongoDB database name |

Example `.env` file:

```dotenv
MYSQL_HOST=localhost
MYSQL_USER=root
MYSQL_PASSWORD=your_mysql_password
MYSQL_DATABASE=chatdbsql

MONGODB_URI=mongodb://localhost:27017
MONGODB_DATABASE=chatdbmongo
```

## Running ChatDB

From the repository root:

```bash
python chatdb/chatdb.py
```

At startup, ChatDB lists available MySQL tables and MongoDB collections. Enter a table or collection name to select a dataset, or enter `upload dataset` to import a CSV file.

## Commands

| Command | Description |
|---|---|
| `explore databases` | List databases and switch to another table or collection |
| `upload dataset` | Upload a CSV file to MySQL or MongoDB |
| `example sql queries` | Generate and execute example queries for a selected SQL table |
| `example mongo queries` | Generate and execute example aggregation pipelines for a selected MongoDB collection |
| `exit` | Exit the program |

## Uploading a CSV

Run `upload dataset` and follow the prompts:

```text
Which database to upload to (sql/mongo): sql
Enter the path to the CSV file: chatdb/data/sql/books.csv
Enter the name for the new dataset: books
```

In MySQL, the CSV is added as a table. In MongoDB, it is added as a collection.

## Example Datasets

The repository includes sample CSV datasets:

- **MySQL:** `books.csv`, `coffee.csv`, `videogames.csv`
- **MongoDB:** `cars.csv`, `hbo.csv`, `Original_data_with_more_rows.csv`

Their names correspond to the SQL tables or MongoDB collections created when uploaded.
