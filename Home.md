## Introduction
This project tries to create a graph database of grid elements in the Important Grid Elements Excel sheet maintained by WRLDC.

Using the csv files and cql (Cypher Query Language) files we load the data into the graph database. Once the data is loaded, we can query the data about the elements.

The advantage of using a graph database is that it is a schema less database, hence it is comparatively easy to change or modify the data schema. On the other hand the graph database we are using doesn't have sophisticated constraints compared to traditional relational databases. Hence we need to be careful while creating/modifying nodes and relationships in the graph database.

The major advantage of using a graph database is that querying is more easy and more performant when the links between nodes is more and frequently queried since the joins are hard-stored in the database.

The next step would be to parse the topology dump file from SCADA and create the graph database.

## How this Database was created
* Using the csv files and cql (Cypher Query Language) files we load the data into the graph database. Once the data is loaded, we can query the data about the elements.

![Neo4j Browser Screen](url)

Example of querying all the lines from the database. Note the length of the query
![Line Fetch Query](url)

Bus Reactors and ICTs queries
![Bus Reactors Query](url)

![ICTs Query](url)
