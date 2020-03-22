Welcome to the findthemasks wiki!

Useful documents:




### Data-quality procedure

When a new hospital appears in the Form Responses 1 Google Sheet, do the following.

* Does it look like a healthcare enterprise? If not, you're done.

* The address will probably appear something like: 

"123 Somestreet, Sometown, WA 12345", or just as "123 Somestreet".  We want to reformat it to look like

123 Somestreet
Sometown WA 12345

* Google-search for the existing address snippet, often including part of the hospital's name, to verify that the address makes sense and to pick up the correct city/zip.

* Paste the necessary updates into the address field (being certain that the street address is absolutely unchanged). Tip: to line-break within a Google Sheets cell, use Ctrl+Enter.

* Check the remaining contributed text for unmistakable errors, capitalize any necessary capitalization, especially city-name.

* If everything looks shipshape, hop over to the "moderated" sheet, and add a single "x" in column A. 

* Refresh the site's data.json file, by loading the following URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

data.json is refreshed every 5 minutes, on the :05s. 
