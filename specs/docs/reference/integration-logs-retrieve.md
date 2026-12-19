---
updatedAt: 2026-12-18T19:24:35.000Z
agentTools:
  projectIndex: https://docs.doppler.com/llms.txt
---

# Retrieve

Retrieve an integration log, including its request and response headers and bodies. Credential headers and request bodies are redacted.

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
    "/v3/integrations/integration/logs/log/{log}": {
      "get": {
        "summary": "Retrieve",
        "description": "Retrieve an integration log, including its request and response headers and bodies. Credential headers and request bodies are redacted.",
        "operationId": "integration-logs-retrieve",
        "parameters": [
          {
            "in": "path",
            "name": "log",
            "schema": {
              "type": "string",
              "format": "uuid"
            },
            "required": true,
            "description": "The log's ID"
          },
          {
            "in": "query",
            "name": "integration",
            "schema": {
              "type": "string"
            },
            "required": true,
            "description": "The integration connection's slug"
          }
        ],
        "responses": {
          "200": {
            "description": "200",
            "content": {
              "application/json": {
                "examples": {
                  "Result": {
                    "value": "{\n  \"log\": {\n    \"id\": \"471f62ae-47a6-46e1-935e-b1dcc2c36605\",\n    \"method\": \"PUT\",\n    \"url\": \"https://api.render.com/v1/services/srv-cs4p7qbtq21c73f8m5pg/env-vars\",\n    \"response_status_code\": 429,\n    \"request_started_at\": \"2026-12-15T17:40:19.012Z\",\n    \"request_completed_at\": \"2026-12-15T17:40:19.354Z\",\n    \"consumer\": {\n      \"slug\": \"5c2b1c8e-3f1d-4a8e-9b6f-2d7e0a1f4c3b\",\n      \"project\": \"billing-service\",\n      \"config\": \"stg\"\n    },\n    \"request\": {\n      \"headers\": {\n        \"Accept\": \"application/json\",\n        \"Authorization\": \"[REDACTED_STRING]\",\n        \"Content-Type\": \"application/json\",\n        \"User-Agent\": \"Doppler\"\n      },\n      \"body\": \"[REDACTED_ARRAY]\"\n    },\n    \"response\": {\n      \"headers\": {\n        \"content-type\": \"application/json; charset=utf-8\",\n        \"date\": \"Tue, 15 Dec 2026 17:40:19 GMT\",\n        \"set-cookie\": \"[REDACTED_STRING]\"\n      },\n      \"body\": {\n        \"id\": \"rate-limit-exceeded\",\n        \"message\": \"Too many requests, please try again later.\"\n      }\n    }\n  }\n}"
                  }
                },
                "schema": {
                  "type": "object",
                  "properties": {
                    "log": {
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
                        },
                        "request": {
                          "type": [
                            "object",
                            "null"
                          ],
                          "description": "The request, or null if Doppler didn't record any content for this request",
                          "properties": {
                            "headers": {
                              "type": [
                                "object",
                                "null"
                              ],
                              "description": "The request headers, with credential headers redacted. Null if there were none or they were too large to record."
                            },
                            "body": {
                              "description": "The request body, or null if there was none or it was too large to record. Always redacted."
                            }
                          }
                        },
                        "response": {
                          "type": [
                            "object",
                            "null"
                          ],
                          "description": "The response, or null if Doppler didn't record any content for this request",
                          "properties": {
                            "headers": {
                              "type": [
                                "object",
                                "null"
                              ],
                              "description": "The response headers, with credential headers redacted. Null if there were none or they were too large to record."
                            },
                            "body": {
                              "description": "The response body, or null if there was none or it was too large to record."
                            }
                          }
                        }
                      }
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