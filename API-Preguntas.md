
# Preguntas

### /api/preguntas
```json
{  
   "get":{  
      "tags":[  
         "pregunta-resource"
      ],
      "summary":"getAllPreguntas",
      "operationId":"getAllPreguntasUsingGET",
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
                  "$ref":"#/definitions/Pregunta"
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
   },
   "post":{  
      "tags":[  
         "pregunta-resource"
      ],
      "summary":"createPregunta",
      "operationId":"createPreguntaUsingPOST",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "parameters":[  
         {  
            "in":"body",
            "name":"pregunta",
            "description":"pregunta",
            "required":true,
            "schema":{  
               "$ref":"#/definitions/Pregunta"
            }
         }
      ],
      "responses":{  
         "200":{  
            "description":"OK",
            "schema":{  
               "$ref":"#/definitions/Pregunta"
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
   },
   "put":{  
      "tags":[  
         "pregunta-resource"
      ],
      "summary":"updatePregunta",
      "operationId":"updatePreguntaUsingPUT",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "parameters":[  
         {  
            "in":"body",
            "name":"pregunta",
            "description":"pregunta",
            "required":true,
            "schema":{  
               "$ref":"#/definitions/Pregunta"
            }
         }
      ],
      "responses":{  
         "200":{  
            "description":"OK",
            "schema":{  
               "$ref":"#/definitions/Pregunta"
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


### /api/preguntas/{id}
```json
{  
   "get":{  
      "tags":[  
         "pregunta-resource"
      ],
      "summary":"getPregunta",
      "operationId":"getPreguntaUsingGET",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "parameters":[  
         {  
            "name":"id",
            "in":"path",
            "description":"id",
            "required":true,
            "type":"integer",
            "format":"int64"
         }
      ],
      "responses":{  
         "200":{  
            "description":"OK",
            "schema":{  
               "$ref":"#/definitions/Pregunta"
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
   },
   "delete":{  
      "tags":[  
         "pregunta-resource"
      ],
      "summary":"deletePregunta",
      "operationId":"deletePreguntaUsingDELETE",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "parameters":[  
         {  
            "name":"id",
            "in":"path",
            "description":"id",
            "required":true,
            "type":"integer",
            "format":"int64"
         }
      ],
      "responses":{  
         "200":{  
            "description":"OK"
         },
         "204":{  
            "description":"No Content"
         },
         "401":{  
            "description":"Unauthorized"
         },
         "403":{  
            "description":"Forbidden"
         }
      }
   }
}
```

### Pregunta
```json
{  
   "id":{  
      "type":"integer",
      "format":"int64"
   },
   "informacion":{  
      "type":"string"
   },
   "nombre":{  
      "type":"string"
   },
   "tipo":{  
      "$ref":"#/definitions/TipoPregunta"
   }
}
```
### Preguntas de una seccion
```json
"/api/preguntas/seccion/{seccionId}": {
"get": {
"tags": [
"pregunta-resource"
],
"summary": "findPreguntasBySeccion",
"operationId": "findPreguntasBySeccionUsingGET",
"consumes": [
"application/json"
],
"produces": [
"application/json"
],
"parameters": [
{
"name": "seccionId",
"in": "path",
"description": "seccionId",
"required": true,
"type": "integer",
"format": "int64"
}
],
"responses": {
"200": {
"description": "OK",
"schema": {
"type": "array",
"items": {
"$ref": "#/definitions/Pregunta"
}
}
},
"401": {
"description": "Unauthorized"
},
"403": {
"description": "Forbidden"
},
"404": {
"description": "Not Found"
}
}
},
```

# POST preguntas a seccion
```json
"post": {
"tags": [
"pregunta-resource"
],
"summary": "updatePreguntasSection",
"operationId": "updatePreguntasSectionUsingPOST",
"consumes": [
"application/json"
],
"produces": [
"application/json"
],
"parameters": [
{
"in": "body",
"name": "preguntas",
"description": "preguntas",
"required": true,
"schema": {
"type": "array",
"items": {
"$ref": "#/definitions/Pregunta"
}
}
},
{
"name": "seccionId",
"in": "path",
"description": "seccionId",
"required": true,
"type": "integer",
"format": "int64"
}
],
"responses": {
"200": {
"description": "OK"
},
"201": {
"description": "Created"
},
"401": {
"description": "Unauthorized"
},
"403": {
"description": "Forbidden"
},
"404": {
"description": "Not Found"
}
}
}
}
```

### TipoPregunta
```json
{  
   "id":{  
      "type":"integer",
      "format":"int64"
   },
   "nombre":{  
      "type":"string"
   }
}
```
