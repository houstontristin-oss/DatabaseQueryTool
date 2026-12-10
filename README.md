# Warmup — Prediction Market Query Tool

Warmup is a collaborative Python project that allows users to search prediction-market data through a custom SQL-like query language. The application translates user-written queries into structured conditions, retrieves matching records from Google Cloud Firestore, and displays the results in a command-line interface.

The project brought together language parsing, database integration, and query processing to create a more accessible way to explore prediction-market information.

## My Contributions

My primary responsibility was the Firebase and Firestore side of the project, where I worked on connecting the application to its cloud database and supporting the query-processing workflow.

My contributions included:

- **Firebase and Firestore Setup:** Created the Firebase project and configured the Firestore environment used by the application.
- **Team Collaboration:** Set up access and invited a teammate to the Firebase project to support shared development.
- **Query Processing:** Defined the `get_single_query_ids` function to retrieve market IDs matching individual query conditions.
- **Additional Filtering Support:** Extended `get_single_query_ids` to support `is empty` and `is not empty` conditions.
- **Parser Development:** Implemented parser functionality to help translate user input into structured queries.
- **Debugging:** Tested functionality, investigated issues, and helped resolve problems during development.

## Features

- Custom SQL-like query language for searching prediction markets.
- Query parsing and validation using PyParsing.
- Firebase and Google Cloud Firestore integration.
- Filtering using comparison operators, text matching, and empty-value checks.
- Command-line interface with formatted search results.
- JSON-based market data importing and database administration.

## Technologies

- Python
- Firebase
- Google Cloud Firestore
- PyParsing
- Firebase Admin SDK
- JSON
- Tabulate

## How It Works

1. Users enter a query through the command-line interface.
2. The parser validates the query and converts it into a structured representation.
3. The application processes the query conditions and identifies matching market records.
4. Firestore retrieves the relevant data.
5. Results are displayed in a formatted terminal table.

## Collaboration and Development

One of the strongest aspects of this project was how the team organized its development process.

We divided into two groups, established clear responsibilities, and maintained communication throughout development. We also created a shared notation document to define our query language and establish how the different components of the application would communicate.

This helped us divide the workload evenly while allowing each group to develop its portion of the application independently.

## What I Learned

This project gave me practical experience working with cloud databases and integrating separate software components into a shared application.

Some of my biggest learning experiences included:

- Setting up and configuring a Firebase and Firestore environment.
- Connecting Python applications to cloud-hosted databases.
- Designing functions to retrieve and filter database records.
- Implementing query parsing and handling additional filtering conditions.
- Debugging interactions between independently developed components.
- Collaborating through shared documentation, communication, and clearly defined responsibilities.

Warmup strengthened my understanding of how database systems, language parsing, and application logic work together in a collaborative software project.
