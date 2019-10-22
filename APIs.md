# API Calls

## Base URL
All URLs referenced in the documentation use the following

    http://localhost:8080
To make calls, add the endpoint to the address.
Example: http://localhost:8080/ to get all Contacts. 

## Contacts
 Get Contacts
 Endpoints:  */contacts/*
Action: Returns all contacts via **GET** request
Arguments: PageNo
*(To be added: size of list)*

Create Contact

    firstName: The first name of the contact.
    lastName: The last name of the contact.
    address: The address of the contact.
    phonenumber: The Phone Number of the contact.
    email: The email address of the contact.
    timeAdded: When the Contact was created.
    city: The City the contact lives in.
    state: The State the contact lives in.
    pronoun: The pronoun the user uses. Defaults to He/She/They etc.
    additionalNotes: Any additional notes about the contact.
    lastEdited: When the contact was updated.
    geoLocation_lat: The Latitude. Uses the Google Maps API.
    geoLocation_lng: The Longitude. Uses the Google Maps API.
    preferredName: Any nicknames the contact goes by.
    editedBy: The last user to edit the contact.
    Preferences
          votedInMidterms: whether the user voted in the midterms.
          politicalViews: Where does the user lie?
          supportM4A: Level of support for Medicare for All.
          incomeLevel: How much money does the user make?

Action: Creates a Contact via the **POST** request
Arguments: 
            Req: the Request from the application
            Res: the Response to be Returns.
Returns: Status 200 Response that a contact was created.  

### getContact
Endpoint: */contacts/:id*
Action: Given an ID, returns an individual contact
Arguments:
	ID: A string of the desired ID
Returns: A contact data type.

### delete Contact

### update Contact

	

## Search