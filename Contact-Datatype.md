**Datatype:** A Contact page representing the type of people that will be called

**Found in:** 
- [./Contact.js](https://github.com/lawrencethomp/business_app_nodeapi/blob/master/Contact.js)
- ./controllers/SearchController.js
- ./controllers/ContactContoller.js
- ./test/seeds/contactSeed.js

**Fields:**
* firstName: {type: String, required: true},
* lastName: {type: String, required: true},
* address: {type: String, required: true},
* phonenumber: {type: String, required: true},
* email: {type: String, required: false},
* timeAdded: String,
* pronoun: String,
* additionalNotes: Array,
* city: String,
* state: String,
* lastEdited: String,
* geoLocation_lat : String,
* geoLocation_lng : String,
* preferredName: String,
* editedBy: String,
* zipcode: String,
* preferences: {
    * supportACA: String,
    * votedInMidterms : String,
    * politicalViews : String,
    * supportM4A : String,
    * incomeLevel: String,
  },
* addedBy: String,