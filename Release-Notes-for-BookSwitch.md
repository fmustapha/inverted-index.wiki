# BookSwitch Release Notes			April 2nd, 2017
### Version 1.0.0

### Definition
An Inverted Index is a mapping of words to their location in a set of documents. This data structure is used by modern search engines to process user submitted queries. Another application of this data structure are e.g. Cell phone Lookup (where you have a phone book with contacts and you type in a person’s phone  number which in turn brings out the contact details of the person associated with it). BookSwitch is an implementation of an inverted index. 

BookSwitch uses the elastic search method, which is designed to allow very fast full-text searches. The Elastic Search method performs near real-time searches and provides a scalable search solution. Using this kind of search, an index can easily be recovered in a case of a server crash.

### Purpose
The purpose of BookSwitch inverted index is to perform near real-time searches and to automatically index JSON documents.


### Features 
* Users can click on `Upload file` button to upload file(s). It allows multiple upload of JSON file in this structure.
* It validates file upon upload.
* Only uploaded files can be indexed
* Users can select a file to be indexed and click on `Create Index` button.
* Inverted-index and Search results are displayed in tabular format.
* Users can search for word(s) from file(s) that have been indexed and view results in tabular format.
* Users can select a file to search from, enter search terms and view results.
* A short ‘About’ message for the BookSwitch app is always to the left of the page.

### Contact
You can contact us by sending a mail to faith.mustapha@andela.com with the subject titled ‘BookSwitch’.
Enjoy the app on  BookSwitch