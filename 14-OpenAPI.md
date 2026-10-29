# OpenAPI

## Definition and Documentation

- OpenAPI Specification (formerly Swagger Specification) is an API description format for REST APIs.
    - https://swagger.io/specification/
- The OpenAPI Specification (OAS) was donated to the Linux Foundation under the OpenAPI Initiative in 2015.
    - https://github.com/OAI/OpenAPI-Specification

### Key Features of OpenAPI
- **Standardized Format**: YAML or JSON format for API definitions.
- **Interactive Documentation**: Tools like Swagger UI that generate interactive documentation.
- **Code Generation**: Automatically generate client libraries, server stubs, and even API documentation from specifications.
    - https://swagger.io/docs/specification/v3_0/about/

## Core Components of an OpenAPI Document
- **Basic Structure**:
    - `openapi`: The version of the OpenAPI Specification.
    - `info`: Metadata about the API (title, version, description).
    - `servers` (optional): Defines server URLs where the API is hosted.
    - `security` (optional): Declares security requirements for the API or individual operations; the schemes are defined in `components`.
    - `paths`: The available endpoints and their operations.
    - `components` (optional): Reusable components, such as schemas, parameters, responses, request bodies, and security schemes.
    - `tags` (optional): Names and descriptions used to group operations in documentation.
    - `externalDocs` (optional): A link to additional documentation.

### OpenAPI Specification Structure

- Format: YAML or JSON.
- YAML: YAML is a human-readable data serialization language. 
- Example of YAML Structure (metadata and servers):
    ```yaml
    openapi: 3.0.1
    info:
        title: Sample API
        description: Optional multiline or single-line description in [CommonMark](http://commonmark.org/help/) or HTML.
        version: 0.1.9

    servers:
        - url: http://api.example.com/v1
            description: Optional server description, e.g. Main (production) server
        - url: http://staging-api.example.com
            description: Optional server description, e.g. Internal staging server for testing
    ```

### Defining API Endpoints with OpenAPI

- Paths Object:
    - Specifies each resource path and available operations (GET, POST, etc.).
    - Each operation contains details like parameters, responses, and request bodies.
    ```yaml
    paths:
        /lists/{listId}:
            get:
                summary: Returns a shopping list.
                parameters:
                    - name: listId
                        in: path
                        required: true
                        schema:
                            type: string
                responses:
                    "200": # status code
                        description: The requested shopping list (without the list of items, for simplicity)
                        content:
                            application/json:
                                schema:
                                    type: object
                                    properties:
                                        id:
                                            type: string
                                        name:
                                            type: string
                    "404":
                        description: Shopping list not found
                        content:
                        application/json:
                            schema:
                            type: object
                            properties:
                                error:
                                type: string
                                example: Shopping list not found
    ```

- This OpenAPI sample corresponds to the following response formats:
    ```json
    {
    "id": "1",
    "name": "Groceries"
    }
    ```

    ```json
    {
    "error": "Shopping list not found"
    }
    ```

## OpenAPI: Shopping List Web API

- A web API is built around three concepts:
    - **Resources** are identified by URIs.
    - **Representations** define the format used to exchange resource data, such as JSON.
        - The `Content-Type` and `Accept` headers describe the formats sent and accepted.
    - **Operations** define the actions supported by each resource, such as `GET`, `PUT`, `POST`, and `DELETE`.

### Designing the API

- Defining the features of the application:
    - Retrieve all shopping lists.
    - Retrieve, create, update, and delete a shopping list.
    - Add, partially update, and remove items from a shopping list.
    - Use JSON for all requests and responses.

#### Representations

- The shopping lists app exchanges resource data in JSON format.
- Requests and responses use JSON.

#### Application Resources and Operations

- `/api/lists`
    - `GET`: retrieve all shopping lists.
    - `POST`: create a shopping list.
- `/api/lists/{id}`
    - `GET`: retrieve a specific shopping list.
    - `PUT`: replace a shopping list.
    - `DELETE`: delete a shopping list.
- `/api/lists/{id}/items`
    - `POST`: add an item to a shopping list.
- `/api/lists/{id}/items/{itemId}`
    - `DELETE`: remove an item from a shopping list.
    - `PATCH`: partially update an item in a shopping list.

#### Generating OpenAPI Documentation with AI

- Use AI to generate a first draft of the OpenAPI specification from the API requirements.
    - Indicating the features, resources, operations and representations.
- Ask for the output in valid OpenAPI YAML.
- Review the result and check that paths, schemas, responses, and security settings match the actual API.
- Validate and update the documentation before using it.

### Resources and Operations

- Using the server URL as: `http://localhost:8000/api`
- Paths of the resources:
    ```yaml
    paths:
        /lists: ...
        /lists/{id}: ...
        /lists/{id}/items: ...
        /lists/{id}/items/{itemId}: ...
    ```


- Operations:
    ```yaml
    paths:
        /lists:
            get: ...
            post: ...
        /lists/{id}:
            get: ...
            put: ...
            delete: ...
        /lists/{id}/items: ...
            post: ...
        /lists/{id}/items/{itemId}: ...
            delete: ...
            patch: ...
    ```

### Version, Metadata Info, Servers, Tags

```yaml
openapi: 3.0.1
info:
    title: Shopping Lists API
    description: This is an API for managing shopping lists and its items
    contact:
        email: myemail@isel.pt
    license:
        name: Apache 2.0
        url: http://www.apache.org/licenses/LICENSE-2.0.html
    version: 1.0.0
servers:
    - description: Localhost server for testing API
    url: http://localhost:8000/api
tags:
- name: Lists
- name: Items
```

### OpenAPI Components Section

- Components section allows to **reuse** response or body schemas or common parameters.
- All components can be referenced using `$ref`.
- Documentation in:
    - https://swagger.io/docs/specification/v3_0/components/

#### Operation: Update the name of a Shopping List

- Details of the update operation for the resource path `/lists/{id}`:
    - Note the use of the tag, the reference to the component parameters, schemas and responses.
```yaml
paths:
  /lists/{id}:
    parameters:
      - $ref: '#/components/parameters/ListId'
    put:
      tags: [Lists]
      summary: Update the name of a shopping list
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ShoppingListCreate'
      responses:
        '200':
          description: List updated
          content:
            application/json:
              schema:
                type: object
                properties:
                  message:
                    type: string
                    example: List with id 3 updated.
                  list:
                    $ref: '#/components/schemas/ShoppingList'
        '400':
          $ref: '#/components/responses/BadRequest'
        '404':
          $ref: '#/components/responses/NotFound'
```

- The component session for the update operation:

```yaml
components:
  parameters:
    ListId:
      name: id
      in: path
      required: true
      schema:
        type: integer
  responses:
    BadRequest:
      description: Invalid parameter
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    NotFound:
      description: List or item not found
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
  schemas:
    Error:
      type: object
      properties:
        message:
          type: string
        description:
          type: string
    ShoppingListCreate:
      type: object
      required: [name]
      properties:
        name:
          type: string
          minLength: 1
    ShoppingList:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        items:
          type: array
          items:
            $ref: '#/components/schemas/Item'
    Item:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        quantity:
          type: integer
        bought:
          type: boolean
```


## 3. Swagger User Interface

- **Swagger UI** is an interactive interface that presents the documentation for an API defined with OpenAPI.
    - Allows you to browse the API documentation in a **user-friendly graphical** format through an HTML page.
    - When configured in Express, it also allows you to **test endpoints** directly on the application server.

### Express Integration

- Consider an API specification is in `./docs/openapi.yaml` (**e.g.**, the shopping lists OpenAPI Documentation).
- The following modules are useful:
    - `swagger-ui-express`: generated API docs from express, based on a Swagger file (json or yaml).
    - `yamljs`: load YAML file with the API specification.
- The result is an interactive documentation for your API hosted from your API server via a route.
- Install with NPM:
    ```bash
    npm install swagger-ui-express yamljs
    ```
- In file `server.mjs`, add the use of these modules such as:
    ```javascript
    import swaggerUi from 'swagger-ui-express';
    import yaml from 'yamljs';

    const PORT = 8000;  // Port number for the tests
    const app = express(); // Express function returns an app

    const swaggerDocument = yaml.load('./docs/openapi.yaml');

    app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(swaggerDocument));
    ```

- With the application server running, access to the interactive documentation in the browser:
    - http://localhost:8000/api-docs/


### Complete OpenAPI for Tasks API

- The yaml documentation is available at: [shopping-lists-app/docs/openapiyaml][openapi-yaml]
- The complete code is available at: [shopping-lists-app/][shopping-lists-app-with-openapi]

---
[openapi-yaml]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/blob/91e95739ae1b198b6613b3108c0a327f5c18e028/docs/openapi.yaml
[shopping-lists-app-with-openapi]: https://github.com/isel-leic-ipw/2627-leic33D-34D-shopping-lists-app/blob/91e95739ae1b198b6613b3108c0a327f5c18e028

