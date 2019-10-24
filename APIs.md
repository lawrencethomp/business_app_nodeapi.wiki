# API Calls

## Base URL
All URLs referenced in the documentation use the following <br/>

    http://localhost:8080
To make calls, add the endpoint to the address. <br/>
Example: http://localhost:8080/ to get all Contacts. <br/>

## Contacts
 ### getContacts <br/>
***
 **Endpoints:**  */contacts/* <br/>
**Action:** Returns all contacts via **GET** request <br/>
**Arguments:** PageNo <br/>
*(To be added: size of list)* <br/>

### createContact <br/> 
***
    firstName: The first name of the contact. <br/>
    lastName: The last name of the contact. <br/>
    address: The address of the contact. <br/>
    phonenumber: The Phone Number of the contact. <br/>
    email: The email address of the contact. <br/>
    timeAdded: When the Contact was created. <br/>
    city: The City the contact lives in. <br/>
    state: The State the contact lives in. <br/>
    pronoun: The pronoun the user uses. Defaults to He/She/They etc. <br/>
    additionalNotes: Any additional notes about the contact. <br/>
    lastEdited: When the contact was updated. <br/>
    geoLocation_lat: The Latitude. Uses the Google Maps API. <br/>
    geoLocation_lng: The Longitude. Uses the Google Maps API. <br/>
    preferredName: Any nicknames the contact goes by. <br/>
    editedBy: The last user to edit the contact. <br/>
    Preferences <br/>
          votedInMidterms: whether the user voted in the midterms. <br/>
          politicalViews: Where does the user lie? <br/>
          supportM4A: Level of support for Medicare for All. <br/>
          incomeLevel: How much money does the user make? <br/>

**Action:** Creates a Contact via the **POST** request <br/>
**Arguments:** <br/>
            Req: the Request from the application <br/>
            Res: the Response to be Returns. <br/>
**Returns:** Status 200 Response that the contact was created. <br/>  

### getContact 
***
**Endpoint:** */contacts/:id* <br/>
**Action:** Given an ID, returns an individual contact <br/>
**Arguments:** <br/>
	ID: A string of the desired ID to be retrieved <br/>
**Returns:** Status 200 with the contact being sent. <br/>

### deleteContact
***
 **Endpoint:** */contacts/:id* <br/>
 **Action:** Given an ID, deletes a contact via **DELETE** request <br/>
 **Arguments:** <br/>
       **ID:** A string of the desired ID to be deleted <br/>
 **Returns:** Status 200 with the string _Contact was deleted_ <br/>
### updateContact
***
 **Endpoint:** _/contacts/:id_ <br/>
 **Action:** Given an ID, updates a contact via the **UPDATE** request <br/>
 **Arguments:** <br/>
      ID: A string of the desired ID to be updated. <br/>

	

## Search
### search 
***
**Endpoint:** _/search/_ <br/>
**Action:** Performs a basic search<br/> 
**Arguments:** <br/>
>     firstName:  
>     lastName:     
>     address:  
>     phonenumber: 
>     email:  
>     city:  
>     state:  
>     zipcode:  
**Returns:** A list of Contacts based on search conditions.