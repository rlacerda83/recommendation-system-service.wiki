### JSON format

```
{
   "product":{
      "label":"product",
      "properties":{
         "name":"Product 5",
         "id":5
      }
   },
   "category": 1, -- It's not required 
   "limit":1 -- It's not required 
}
```
The default limit is 5.

If the category was informed, the search will be only on products that have the category.

### API Methods

Request Type  | URL                            | Description   
:-------------|:-------------------------------|:--------------------------- 
GET           | recommendation/view-also-view  | Returns a listing of products that people also viewed
GET           | recommendation/ViewBought      | Returns a listing of products that people buy after seeing the product



[← Edges Management](https://github.com/rlacerda83/recommendation-system-service/wiki/Edges Management) | [Making Requests To API →](https://github.com/rlacerda83/recommendation-system-service/wiki/Making-Requests-To-API)