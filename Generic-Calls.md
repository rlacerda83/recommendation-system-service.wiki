### CLEAR DATA

Warning, this method will remove all vertices and edges.

Request Type | URL                 | Description   
:------------|:--------------------|:--------------------------- 
GET          | gremlin/clear-data  | Remove all vertex and edges

### QUERY

This method performs any query on Gremlin format.

```json
{
   "query":"g.V()"
}
```

This call will return all vertices.

Request Type | URL                 | Description   
:------------|:--------------------|:--------------------------- 
GET          | gremlin/run-query   | Execute query

[← Configuration](https://github.com/rlacerda83/recommendation-system-service/wiki/Configuration) | [Vertex Management →](https://github.com/rlacerda83/recommendation-system-service/wiki/Vertex Management)