### JSON format

* For creating and updating vertices use this JSON:

```
{
   "vertex":{
      "label":"user",
      "properties":{
         "name":"Rodrigo Lacerda",
         "id":10
      }
   }
}
```

* To remove vertex properties, use this JSON:

```
{
   "vertex":{
      "properties":[
         "id"
      ]
   }
}
```

### API Methods

Request Type     | URL                            | Description   
:----------------|:-------------------------------|:--------------------------- 
GET              | api/vertex                     | Returns all vertex
GET              | api/vertex/id                  | Returns vertex by id
DELETE           | api/vertex/id                  | Deletes the vertex by id
POST             | api/vertex                     | Create new vertex
PUT              | api/vertex/id                  | Update vertex by id
PUT              | api/vertex/id/remove-property  | Remove vertex properties by id


[← Generic Calls](https://github.com/rlacerda83/recommendation-system-service/wiki/Generic Calls) | [Edges Management →](https://github.com/rlacerda83/recommendation-system-service/wiki/Edges Management)