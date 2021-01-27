There is a known issue where if your Azure Function uses a custom route it will not show the actions inside of Logic App.
[Discover HttpTrigger Functions from Logic App does not work with custom routes](https://github.com/Azure/Azure-Functions/issues/621)

The following is referenced as the solution
_You can get around it by providing an OpenAPI definition for the function and we will render the card based on the path parameters specified in swagger. Can also not use route if need to show in Logic Apps._

Perform the following steps to achieve this
1. In an editor open the swagger file liquidtransformfunctionapp.swagger
1. Change the metadata for host to match where you running your azure function
1. Post the file in a publically accessible URL
1. Navigate to your Function App inside of the Azure Portal
1. On the left-hand side menu select "API Definition"
1. In the API definition field location past in your URL.  At the time of writing this, **it must be Swagger 2.0 metadata and the URL must be publically accessible.**

You should now be able to call your function with your parameters from inside your Logic App
![image](https://user-images.githubusercontent.com/6555327/105946153-e78f9280-6023-11eb-9235-0ba3177bbc6b.png)


Side Note: If you want to have Azure API Management in front of your call the Azure Function (reverse proxy, caching, etc.) you could use the HTTP swagger connector in your Logic App.