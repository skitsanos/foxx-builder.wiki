First, you will need to download the latest version of Foxx Builder from GitHub. Once you have it downloaded, you can create a new project by creating a new folder and adding the following basic structure:

```
myproject/
--/src/
----/routes/
------/users/
---- index.js
---- setup.js
-- manifest.json
-- package.json
```

In this structure, the '/routes' folder is where you will define all your API service handlers. Each service handler is a JavaScript file that maps to an HTTP verb (GET, POST, PUT, DELETE). For example, if you want to handle a GET request for the '/users' endpoint, you would create a 'get.js' file in the '/routes/users' folder.

The 'index.js' file is the entry point for your service, and the 'setup.js' file is used for any setup tasks that need to be performed before your service starts. The 'manifest.json' file is a Service Manifest file, as described on https://www.arangodb.com/docs/stable/foxx-reference-manifest.html .

Once you have your project structure set up, you can start defining your service handlers in the '/routes' folder. Each handler should export a JavaScript object with properties such as 'contentType', 'name', 'body', and 'handler'. The 'handler' property is a function that will be executed when the endpoint is called.

You can use Foxx Builder's context extensions to easily create, read, update, and delete documents in your database. With Foxx Builder, you can focus on building your service logic, and let the framework handle the rest.

To deploy your service, you can use the Foxx CLI to install it in your ArangoDB instance. Once it is installed, you can start using your API service right away.