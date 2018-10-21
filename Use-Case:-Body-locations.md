| ID| Use Case 1|
| :--- | --- |
| **Title**| Add Body-locations|
| **Actors**| Patient|
| **Description/Goal** | The user wants to upload a front and back body-location photo|
| **Pre-condition**| The user must be logged in, the app must be running, the app has permission to access the camera, and the user is about to add a picture to a record |
| **Post-condition**| The user has uploaded two body locations one front and one back|
|**Basic Flow**||
||1. The app prompts the user to take either a front-side/back-side body-location photo |
||2. The user takes their first photo for the record |
||3. The app will check with the user whether the area of concern is centered in the photo(yes/no) |
||4. The user will click yes |
||5. The app lists a page of main body part tags wherein each tag contains subcategory tags of smaller body parts |
||6. The user will navigate through the tags to find the corresponding body-location for their picture |
||7. The app will save the tag with the photo and go to the camera to prompt the user (with a toast message) to now take a picture of the opposite side |
||8. The user will take their second body-location photo |
||9. The app will check with the user whether the area of concern is centered in the photo(yes/no) |
||10. The user will click yes |
||11. The app lists a page of main body part tags wherein each tag contains subcategory tags of smaller body parts|
||12. The user will navigate through the tags to find the corresponding body-location for their picture |
||13. The app will save the tag with the photo and return to the records page where there will be an option to add more body-location photos |
|**Exceptions**||
||4.1 The user clicks no when asked whether the area concern is centered in the photo |
||4.1.1 The app will return to the camera with a toast message to prompt the user to center the area of concern in the picture |
||9.1 The user clicks no when asked whether the area of concern is centered in the photo |
||9.1.1 The app will return to the camera with a toast message to prompt the user to center the area of concern in the picture |
|**Constraints**||
||The body-part location photo must center on the area of concern | 