**Endpoint: "/tag"**

## GET ##

##### Summary #####
Returns all tags

##### Parameters ######

*None*

##### Returns JsonArray ######

```JSON
[  
   {  
      "label": "amzn",
      "id": 1
   },
   {  
      "label": "netflix",
      "id": 2
   }
]
```

## GET/{id} ##

##### Summary #####
Returns the tag with the matching ID or 404 if no matching tag is found

##### Parameters ######

`id (int)`

##### Returns JsonObject ######

````JSON
{  
   "label": "amzn",
   "id": 1
}
````

## POST ##

##### Summary #####
Adds a new tag

##### Parameters ######

Required:
`label (string)`

##### Returns JsonObject ######

````JSON
{
   "label": "netflix",
   "id": 1
}
````

## PUT ##

##### Summary #####
Update an existing tag

##### Parameters ######

Required:
All parameters (you should perform a GET/{id} and submit the full body with the changes

##### Returns JsonObject ######

````JSON
{
   "label": "netflix",
   "id": 1
}
````

## DELETE/{id} ##

##### Summary #####
Delete the series with the given ID

##### Parameters ######

Required:
`id (int)`

##### Returns JsonObject ######
````JSON
{}
````