In order to begin the authorization process, the Importer class will instantiate an AuthInfo object that has the client secret (API key), Client ID, JWT token (if one is present and valid), and IMS_org ID. These should be stored in a JSON file in the working directory of the program using the Importer, and should have the proper read/write permissions to avoid leaking proprietary data. 

It should be in the following format so that the Importer will recognize it

{  
  "api_key":"",  
  "client_secret":"",  
  "jwt_token":"", (optional)  
  "ims_org":""  
}