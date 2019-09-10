# How to Use Postman
## Create New Request
1. Click on the NEW option in the header part. 
2. Click on Request.
3. Enter a Request Name. You can also use the description about the API.
4. Enter a Collection name in the bottom panel and select +Create Collection. Press Save.
5. Select Collections tab in sidebar, then you will notice all the collections folders. select your collection then select the request that you have created
6. Enter the URL in the Address Bar and press Send. 
7. Press Save if you wish to overwrite or press the dropdown as shown and Save as a new request.

For a detailed tutorial on how to create a new request, visti this [link](https://www.toolsqa.com/postman/create-new-request-in-postman/).

## GET Request
* Used to get the information from the server.
* Does not have any side-effects on the server.

### Create GET Request
1. Select GET request from the list of request types.  
2. Enter the URL in the address bar
3. Press Send then look at the Status Code.    
     * Different status codes have different meanings. Some examples are:
          1. 200 - OK, EndPoint is correct and it has returned the desired results.
          2. 400 - BAD REQUEST, Request was not correct, hence the bad request response.

For a detailed tutorial on how to use a GET request, visit this [link](https://www.toolsqa.com/postman/get-request-in-postman/).

## POST Request
* Used when we need to send some additional information inside the body of the request to that are intended to do some modification to the server such as:
     * Update
     * Deletion
     * Addition
### Create POST Request
1. Select POST request from the list of request types.
2. Add a Request Body to our POST request. For that click on Body tab.
3. Click on raw and select format type that the server expects. For example, let's use JSON. Below is a sample JSON body. Change the attribute value to any value you want.

         {
           “FirstName” : “value”
           “LastName” : “value”, 
           “UserName” : “value”,
           “Password” : “value”,
           “Email” : “Value”
         }
4. Press Send and see the Response Body and Response Status. 

For a detailed tutorial on how to use a POST request, visit this [link](https://www.toolsqa.com/postman/post-request-in-postman/).
 
## Response
* Message that is received by the server in return to a Request that we send.
### Response Status and Information
* Status Code
* Time   
* Size

### Response Body
* Pretty
* Raw 
* Preview
* Format Type

### Cookie
* Small files which are related to the server files (website pages).

### Header
* Additional information that is transferred to the user or the server. In postman, the headers can be seen in the Headers tab.

For a detailed tutorial for response, visit this [link](https://www.toolsqa.com/postman/response-in-postman/).

## Other Tutorials:
* [Postman Navigation](https://www.toolsqa.com/postman/postman-navigation/)
* [Request Parameters](https://www.toolsqa.com/postman/request-parameters-in-postman/)
* Postman Advance:
     * [Basic Authentication](https://www.toolsqa.com/postman/basic-authentication-in-postman/)
     * [Environment Variables](https://www.toolsqa.com/postman/environment-variables-in-postman/)
     * [Collections](https://www.toolsqa.com/postman/collections-in-postman/)
     * [Test and Collection Runner](https://www.toolsqa.com/postman/test-and-collection-runner-in-postman/)
     * [Monitor Collections](https://www.toolsqa.com/postman/monitor-collections-in-postman/)
     * [Workflows](https://www.toolsqa.com/postman/workflows-in-postman/)
     * [Pre-request Script](https://www.toolsqa.com/postman/pre-request-script-in-postman/)
     * [Assertion with Chai Assertion Library](https://www.toolsqa.com/postman/assertions-in-postman-with-chai-assertion-library/)
     * [Different Types of Asserts](https://www.toolsqa.com/postman/different-types-of-asserts-in-postman/)
     * [Mock Server](https://www.toolsqa.com/postman/mock-server-in-postman/)
     * [What is a Cookie?](https://www.toolsqa.com/postman/what-is-a-cookie/)
     * [Cookies in Postman](https://www.toolsqa.com/postman/cookies-in-postman/)
     * [Share Session ID across Different Requests](https://www.toolsqa.com/postman/share-session-id-across-different-requests-in-postman/)
     * [Sessions](https://www.toolsqa.com/postman/sessions-in-postman/)
     * [OAuth 2.0 Authorization](https://www.toolsqa.com/postman/oauth-2-0-authorization/)
     * [OAuth 2.0 Authorization with Postman](https://www.toolsqa.com/postman/oauth-2-0-authorization-with-postman/)
     * [Cheat Sheet](https://www.toolsqa.com/postman/postman-cheat-sheet/)
