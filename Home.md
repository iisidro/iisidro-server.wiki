# Bienvenido a la wiki de IISIDRO - Server

Aca encontrarás toda la documentación referida a los distintos endpoints de la app.

Basados en: /v2/api-docs/

## Cuenta Usuario
### /api/account
```json
{  
   "get":{  
      "tags":[  
         "account-resource"
      ],
      "summary":"getAccount",
      "operationId":"getAccountUsingGET",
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
               "$ref":"#/definitions/UserDTO"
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
         "account-resource"
      ],
      "summary":"saveAccount",
      "operationId":"saveAccountUsingPOST",
      "consumes":[  
         "application/json"
      ],
      "produces":[  
         "application/json"
      ],
      "parameters":[  
         {  
            "in":"body",
            "name":"userDTO",
            "description":"userDTO",
            "required":true,
            "schema":{  
               "$ref":"#/definitions/UserDTO"
            }
         }
      ],
      "responses":{  
         "200":{  
            "description":"OK",
            "schema":{  
               "type":"string"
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

### UserDTO
```json
{  
   "properties":{  
      "activated":{  
         "type":"boolean"
      },
      "authorities":{  
         "type":"array",
         "items":{  
            "type":"string"
         }
      },
      "email":{  
         "type":"string"
      },
      "firstName":{  
         "type":"string"
      },
      "langKey":{  
         "type":"string"
      },
      "lastName":{  
         "type":"string"
      },
      "login":{  
         "type":"string"
      },
      "password":{  
         "type":"string"
      }
   }
}
```

