# Warmup Team Project — Prediction Market Query Tool

This was a 3 week warmup team project for Software Engineering. I worked with 3 other classmates to create what is a Python-based command-line application that allows users to search and filter prediction-market data using a custom SQL-like query language. Instead of requiring users to interact directly with a database, the application provides a simple interface for writing queries and retrieving relevant market information.

The project combines language parsing, query processing, and cloud database integration to make prediction-market data easier to explore.

## Features

- **Custom Query Language:** Write SQL-like queries to search prediction markets using familiar operators and logical conditions.
- **Query Parsing:** Uses PyParsing to validate user input and convert queries into a structured representation.
- **Firestore Integration:** Connects to Google Cloud Firestore to retrieve and filter stored prediction-market records.
- **Flexible Filtering:** Supports comparisons, text matching, null checks, and logical operators.
- **Terminal Interface:** Displays matching markets in a readable table, with additional detail available for individual results.
- **Database Administration:** Includes functionality for importing market data from JSON into Firestore.

## Technologies

- Python
- PyParsing
- Google Cloud Firestore
- Firebase Admin SDK
- JSON
- Tabulate

## How It Works

The application follows a straightforward query-processing workflow:

1. **User Input:** The user enters a query through the command-line interface.
2. **Parsing:** PyParsing analyzes the query, validates its structure, and produces a representation that the application can process.
3. **Query Processing:** The application interprets the parsed conditions and prepares the appropriate database filters.
4. **Database Retrieval:** Firestore retrieves matching prediction-market records.
5. **Results:** Matching records are displayed in the terminal using formatted tables.

## Example Queries

The query language supports several comparison and filtering operations.

```sql
volume > 10000
```

```sql
probability >= 0.75
```

```sql
question ?= "Bitcoin"
```

```sql
resolution is null
```

Queries can also combine conditions using logical operators such as `AND`, `OR`, and `NOT`.

## Project Structure

| File | Purpose |
|---|---|
| `main.py` | Command-line interface and application workflow |
| `parser.py` | Query grammar, validation, and parsing |
| `firebase.py` | Firestore query and data retrieval functionality |
| `db.py` | Firebase initialization and database connection |
| `admin.py` | Database administration and JSON data importing |
| `bnf.md` | Documentation of the query language grammar |
| `prediction_markets.json` | Prediction-market sample data |

## Running the Project

The project uses Python 3.14 or later and manages dependencies through `uv`.

1. Clone the repository:

```bash
git clone https://github.com/joeypas/Warmup.git
cd Warmup
```

2. Install dependencies:

```bash
uv sync
```

3. Configure Firebase credentials.

A Firebase service account JSON file and access to the associated Firestore database are required. Keep service-account credentials private and never commit them to a public repository.

4. Start the application:

```bash
uv run python main.py
```

## What I Learned

This project provided practical experience building a custom query language and connecting it to a cloud-hosted database.

Key learning experiences included:

- Designing and implementing a query grammar.
- Using parsing tools to transform human-readable input into structured data.
- Processing logical expressions and comparison operators.
- Connecting Python applications to Firebase and Google Cloud Firestore.
- Working with JSON data and database records.
- Separating application logic, parsing, and database functionality into individual modules.

Warmup demonstrates how programming language concepts, data processing, and database integration can come together to build a useful application.
