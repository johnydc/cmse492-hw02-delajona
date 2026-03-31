# cmse492-hw02-delajona

## Overview

The project question that I explored was “Which actors appear in the films that generate the highest total revenue?” This question was formulated under the conditions that the company was seeking a partnership with a well-known actor or actress to provide new and existing customers with a promotion. While it may be easy to search elsewhere for metrics and data on who may be the best partner for the company, this project shows how you can investigate the data you already collected to identify underlying trends.   

The project was divided into separate workflows, with all workflows joining together to make one cohesive project answering the proposed question. The first part included joining all of the necessary tables together. Since there were multiple tables that needed to be joined together, I created a CTE query that performed all of the necessary JOINs to improve the readability of future queries. Once I had a table with all of the columns I needed for the analysis, I grouped the table on the actors present in the database, so each row would represent one individual actor and their respective data. Included in this portion was filtering the table with minimum requirements for the prospective partner. Lastly, I performed a window function across the table that ranked the actors on how many movies in our database they acted in and the generated revenue of those movies. An additional column was added, averaging these two ranks to create a new summary ranking.   

## Reproduce Workflow

1. Connect to the Database

```bash
docker compose up -d
```

2. Run each Cell in the Notebook!