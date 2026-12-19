---
updatedAt: 2026-12-18T19:24:35.000Z
agentTools:
  projectIndex: https://docs.doppler.com/llms.txt
---

# List

List the requests Doppler made through an integration connection, newest first. Logs past your plan's retention period aren't returned. Requests made for configs whose logs you can't view are left out.

# OpenAPI definition

```json
{
  "openapi": "3.1.0",
  "info": {
    "title": "core",
    "version": "4"
  },
  "servers": [
    {
      "url": "https://api.doppler.com/"
    }
  ],
  "components": {
    "securitySchemes": {
      "sec0": {
        "type": "oauth2",
        "flows": {}
      }
    }
  },
  "security": [
    {
      "sec0": []
    }
  ],
  "paths": {
    "/v3/integrations/integration/logs": {
      "get": {
        "summary": "List",
        "description": "List the requests Doppler made through an integration connection, newest first. Logs past your plan's retention period aren't returned. Requests made for configs whose logs you can't view are left out.",
        "operationId": "integration-logs-list",
        "parameters": [
          {
            "in": "query",
            "name": "integration",
            "schema": {
              "type": "string"
            },
            "required": true,
            "description": "The integration connection's slug"
          },
          {
            "in": "query",
            "name": "page",
            "schema": {
              "type": "integer",
              "format": "int32",
              "default": 1,
              "minimum": 1
            },
            "description": "The page of results to return"
          },
          {
            "in": "query",
            "name": "per_page",
            "schema": {
              "type": "integer",
              "format": "int32",
              "default": 20,
              "minimum": 1,
              "maximum": 100
            },
            "description": "The number of logs per page"
          }
        ],
        "responses": {
          "200": {
            "description": "200",
            "content": {
              "application/json": {
                "examples": {
                  "Result": {
                    "value": "{\n  \"logs\": [\n    {\n      \"id\": \"471f62ae-47a6-46e1-935e-b1dcc2c36605\",\n      \"method\": \"PUT\",\n      \"url\": \"https://api.render.com/v1/services/srv-cs4p7qbtq21c73f8m5pg/env-vars\",\n      \"response_status_code\": 429,\n      \"request_started_at\": \"2026-12-15T17:40:19.012Z\",\n      \"request_completed_at\": \"2026-12-15T17:40:19.354Z\",\n      \"consumer\": {\n        \"slug\": \"5c2b1c8e-3f1d-4a8e-9b6f-2d7e0a1f4c3b\",\n        \"project\": \"billing-service\",\n        \"config\": \"stg\"\n      }\n    },\n    {\n      \"id\": \"9e0d7a42-6b3c-4f1e-8a2d-1c5b7e9f0a64\",\n      \"method\": \"GET\",\n      \"url\": \"https://api.render.com/v1/services?limit=100\",\n      \"response_status_code\": 200,\n      \"request_started_at\": \"2026-12-11T17:12:04.418Z\",\n      \"request_completed_at\": \"2026-12-11T17:12:04.701Z\",\n      \"consumer\": null\n    }\n  ],\n  \"page\": 1,\n  \"has_next_page\": false\n}"
                  }
                },
                "schema": {
                  "type": "object",
                  "properties": {
                    "logs": {
                      "type": "array",
                      "items": {
                        "type": "object",
                        "properties": {
                          "id": {
                            "type": "string",
                            "description": "The log's ID",
                            "example": "471f62ae-47a6-46e1-935e-b1dcc2c36605"
                          },
                          "method": {
                            "type": "string",
                            "description": "The HTTP method of the request",
                            "example": "PUT"
                          },
                          "url": {
                            "type": "string",
                            "description": "The URL of the request",
                            "example": "https://api.render.com/v1/services/srv-cs4p7qbtq21c73f8m5pg/env-vars"
                          },
                          "response_status_code": {
                            "type": [
                              "integer",
                              "null"
                            ],
                            "description": "The HTTP status code of the response, or null if the request got no response",
                            "example": 429
                          },
                          "request_started_at": {
                            "type": "string",
                            "format": "date-time",
                            "example": "2026-12-15T17:40:19.012Z"
                          },
                          "request_completed_at": {
                            "type": "string",
                            "format": "date-time",
                            "example": "2026-12-15T17:40:19.354Z"
                          },
                          "consumer": {
                            "type": [
                              "object",
                              "null"
                            ],
                            "description": "The sync, rotated secret, or dynamic secret that made the request, or null if the connection made it on its own",
                            "properties": {
                              "slug": {
                                "type": [
                                  "string",
                                  "null"
                                ],
                                "description": "The sync or rotated secret's slug, or the dynamic secret's name",
                                "example": "5c2b1c8e-3f1d-4a8e-9b6f-2d7e0a1f4c3b"
                              },
                              "project": {
                                "type": "string",
                                "description": "The project's slug",
                                "example": "billing-service"
                              },
                              "config": {
                                "type": "string",
                                "description": "The config's name",
                                "example": "stg"
                              }
                            }
                          }
                        }
                      }
                    },
                    "page": {
                      "type": "integer",
                      "example": 1
                    },
                    "has_next_page": {
                      "type": "boolean",
                      "example": false
                    }
                  }
                }
              }
            }
          },
          "404": {
            "description": "404",
            "content": {
              "application/json": {
                "examples": {
                  "Result": {
                    "value": "{\n  \"messages\": [\n    \"Integration log does not exist\"\n  ],\n  \"success\": false\n}"
                  }
                }
              }
            }
          }
        }
      }
    }
  },
  "x-readme": {
    "headers": [],
    "explorer-enabled": true,
    "proxy-enabled": false
  },
  "x-readme-fauxas": true
}
```