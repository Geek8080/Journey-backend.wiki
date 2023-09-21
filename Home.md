# Business Requirement
The app will be divided into three parts as mentioned below, with working as defined.
## 1. Journal
This is to write diary entries. When a user attempts to write an entry, a blank page opens. It has Date-time on top left and location on top right. Both are the device specific info. The user then proceeds to write the entry, in simple text format. In bottom, user will get option to add up-to two photos. Once user choose the picture, they will be uploaded to the storage, and a link to photos will be generated. Now the user can click save button on top. A prompt should be shown, that it can't be undone. If user selects to proceed, text is uploaded to the storage, and link is generated. The link for text and photos is sent to the journal service to be updated in the DB. In case user doesn't select to proceed in last step, journal service will get a request to delete the photos
The user should see a list of all the journals sorted by Date-Time, latest first. The view will only have first few lines of journal entry. On clicking, complete entry will load, with pictures.

## 2. 
