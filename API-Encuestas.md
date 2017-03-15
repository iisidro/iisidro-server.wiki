# API Encuestas

## Get encuestas
### /api/encuestas
```json
{
      "summary":"getAllEncuestas",
      "operationId":"getAllEncuestasUsingGET",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "responses":{  
         "200":{  
            "description":"OK",
            "schema":{  
               "type":"array",
               "items":{  
                  "$ref":"#/definitions/Encuesta"
               }
            }
         },
         "401":{  
            "description":"Unauthorized"
         },
         "403":{  
            "description":"Forbidden"
         },
         "404":{  
            "description":"Not Found"
         }
      }
   }

```
## Add encuesta
### POST /api/encuestas
```json
{
"summary":"createEncuesta",
      "operationId":"createEncuestaUsingPOST",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "parameters":[  
         {  
            "in":"body",
            "name":"encuesta",
            "description":"encuesta",
            "required":true,
            "schema":{  
               "$ref":"#/definitions/Encuesta"
            }
         }
      ],
      "responses":{  
         "200":{  
            "description":"OK",
            "schema":{  
               "$ref":"#/definitions/Encuesta"
            }
         },
         "201":{  
            "description":"Created"
         },
         "401":{  
            "description":"Unauthorized"
         },
         "403":{  
            "description":"Forbidden"
         },
         "404":{  
            "description":"Not Found"
         }
      }
   }
}
```
## Actualizar encuesta
### PUT /api/encuestas
{
      "summary":"updateEncuesta",
      "operationId":"updateEncuestaUsingPUT",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "parameters":[  
         {  
            "in":"body",
            "name":"encuesta",
            "description":"encuesta",
            "required":true,
            "schema":{  
               "$ref":"#/definitions/Encuesta"
            }
         }
      ],
      "responses":{  
         "200":{  
            "description":"OK",
            "schema":{  
               "$ref":"#/definitions/Encuesta"
            }
         },
         "201":{  
            "description":"Created"
         },
         "401":{  
            "description":"Unauthorized"
         },
         "403":{  
            "description":"Forbidden"
         },
         "404":{  
            "description":"Not Found"
         }
      }
   }
}
```