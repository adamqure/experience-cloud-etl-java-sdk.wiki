In order to begin the authentication process, the Importer class will instantiate an AuthInfo object. 
   
This object will have the following fields, containing information each client should have:
* Client Secret
* Client ID (API key)
* JWT token (if one is present and valid)
* IMS_org ID   

These should be stored in a JSON file in the working directory of the program using the Importer.

This JSON file should be named "config.json" and be in the following format so that the Importer will recognize it

{  
  "api_key":"",  
  "client_secret":"",  
  "jwt_token":"", (optional)  
  "ims_org":""  
}