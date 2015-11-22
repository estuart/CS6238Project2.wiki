**Note:** All requests will fail with HTTP status `401-Unauthorized` if not "logged-in"

* **POST** `/s2dr/login`
    * Authenticates as user and begins a session
    * Request Body (must be of type `form-data`):
    ```
    Request Body: {
        'username': '${username}',
        'password': '${password}'
    }
    ```
    * Will return a 200 upon successful login
* **POST** `/s2dr/upload`
    * Adds a document to the server
    * Will return a 201 upon successfully saving the document. The response header's "Location" field will hold the URI to access the document.
    * Request Body (must be of type `form-data`):
    ```
    Request Body: { 
        'document': '${documentBitStream}',
        'documentName': '${documentName}',
        'securityFlag': '${securityFlag}'
    }
    ```
    * The server will enforce that the securityFlag param is "NONE", "INTEGRITY", or "CONFIDENTIALITY"
    
* **GET** `/s2dr/document/${documentId}`
    * Download a document specified by `${documentId}`
    * Will return a 404 if there is not a document with the given `${documentId}`
* **PUT** `/s2dr/document/${documentId}`
    * Allows a client to delegate permissions
    * Will return a 200 of the operation was successful
    * Request Body (must be of type `JSON(application/json)`)
    ```
    Request Body {
        'permission': '${permission}',
        'userId': ${userId},
        'canPropogate': ${canPropogate}
    }
    ```
    * The `userId` parameter should be an integer
    * The server will enforce that the `permission` param is "READ", "WRITE", "BOTH", or "OWNER"
    * The server will enforce that the `canPropogate` param is either "true" or "false"
* **DELETE** `/s2dr/document/${documentId}`
    * Deletes the document specified by `${documentId}`
    * Will return a 200 upon successful deletion
* **POST**: `/s2dr/logout`
    * Ends the current session for the user
    * Will return a 200 upon successful logout