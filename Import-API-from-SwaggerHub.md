You can import an OpenAPI (Swagger) definitions from SwaggerHub to ReadyAPI projects to use them in functional, load, and security tests or as the basis for creating virtual APIs.

There are two ways to import an OpenAPI (Swagger) definition from SwaggerHub:

1. Create a new project from an OpenAPI definition.

2. Add an OpenAPI definition to an existing project.

## Create a project from a definition

To create a new project based on an OpenAPI definition, follow these steps:

1. In ReadyAPI, select **File > New Project** from the main menu.

  ![Creating new project](/SmartBear/readyapi-swaggerhub-plugin/wiki/images/new-project.png)
  
  -- or --
  
  On the Dashboard, click **New Project** on the **New Test** tile.
  
  ![Creating new project](/SmartBear/readyapi-swaggerhub-plugin/wiki/images/from-tile.png)
  
2. In the subsequent dialog, switch to the **API definition** tab, select **Swagger/OpenAPI Definition (REST)**, and specify project details:

  * Enter the project name.
  
  * Browse for or enter the URL of the OpenAPI definition.
  
  * Enter **Default Media Type**  that ReadyAPI will use for the requests in which no media type is specified.
  
  ![Specifying project details](/SmartBear/readyapi-swaggerhub-plugin/wiki/images/project-details.png)

3. Click **OK**.

## Add to an existing project

To import an OpenAPI definition to an existing project, follow these steps:

1. Right-click the needed project in the ReadyAPI Navigator panel and select **Import Swagger/OpenAPI Definition**.

2. In the subsequent dialog, set the following options:

  * **Swagger/OpenAPI Definition** - The URL or location of the OpenAPI definition.
  
  * **Default Media Type** - The media type the ReadyAPI will use for the requests with no media types specified.
  
  ![Adding a definition to a project](/SmartBear/readyapi-swaggerhub-plugin/wiki/images/add-definition.png)
  
3. Click **OK**.

## Import a private definition

To import a private OpenAPI definition from SwaggerHub, follow these steps:

1. Right-click a project in the ReadyAPI Navigator panel and select **Import From SwaggerHub**.

2. Log in to your SwaggerHub account by entering the account credentials to the **Loging** and **Password** fields.
  
  **Note**: You can log in to SwaggerHub only with your SwaggerHub account, not with the GitHub one.

3. (Optional) Select the **Remember me** check box to save your SwaggerHub account information.

4. Enter the name, owner, title, or description of the needed definition in the **Search** field and click **Search**.

  **Note**: The Search field is case-insensitive. Multiple words, for example, petstore server, are treated as an exact substring search - all the words in that exact order. You do not need to enclose the phrase in the quotation marks.
  
5. Select the **My APIs only** check box to filter out the search results.

6. Select the definition in the table. If the definition has multiple versions, select the needed one in the **Versions** column.

7. Click **OK**.

  ![Importing a private definition](/SmartBear/readyapi-swaggerhub-plugin/wiki/images/import-definition.png)