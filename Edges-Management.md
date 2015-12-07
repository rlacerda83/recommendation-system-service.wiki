### JSON format

* To create edges, use this JSON:

```
{
   "edge":{
      "label":"view",
      "properties":{
         "created_at":"2015-10-21 12:45:34"
      }
   },
   "vertexIn":{
      "label":"user",
      "properties":{
         "name":"Rodrigo",
         "id":1
      }
   },
   "vertexOut":{
      "label":"product",
      "properties":{
         "name":"Jason",
         "id":2
      }
   }
}

```

If the vertex does not exist, they will be created.

* To update edges, use this JSON:

```
{
   "edge":{
      "label":"view",
      "properties":{
         "created_at":"2015-10-21 12:45:34"
      }
   }
}

```

* To remove edges properties, use this JSON:

```
{
   "edge":{
      "properties":[
         "id"
      ]
   }
}
```

### API Methods

Request Type     | URL                           | Description   
:----------------|:------------------------------|:--------------------------- 
GET              | api/edges                     | Returns all edges
GET              | api/edges/id                  | Returns edge by id
DELETE           | api/edges/id                  | Deletes edge by id
POST             | api/edges                     | Create new edge
PUT              | api/edges/id                  | Update edge by id
PUT              | api/edges/id/remove-property  | Remove edge properties by id


[← Vertex Management](https://github.com/rlacerda83/recommendation-system-service/wiki/Vertex Management) | [Product Recommendation →](https://github.com/rlacerda83/recommendation-system-service/wiki/Product Recommendation)