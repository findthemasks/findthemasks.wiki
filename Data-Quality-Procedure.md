## Data-quality procedure

### New Hospitals

When a new hospital appears in the "Form Responses 1" Google Sheet, do the following.

* Does it look like a healthcare enterprise? If not, you're done.

* The address will probably appear something like: 

"123 Somestreet, Sometown, WA 12345", or just as "123 Somestreet".  We want to reformat it to look like

123 Somestreet

Sometown WA 12345

* Google-search for the existing address snippet, often including part of the hospital's name, to verify that the address makes sense and to pick up the correct city/zip.

* Paste the necessary updates into the address field (being certain that the street address is absolutely unchanged). Tip: to line-break within a Google Sheets cell, use Ctrl+Enter.

* For New York City locations, specify the borough as well as the city in the "City" field - ie "New York - Bronx" or "New York - Manhattan"

* Check the remaining contributed text for unmistakable errors, capitalize any necessary capitalization, especially city-name.

* Make sure there are no extra spaces after the city name. With our current script, differences in extra spaces around the same city name will cause the script to create a new listing for the same city.

* If there is a link in the instructions, convert plain text to a clickable link by formatting it using <a href=" > tags. Note that a period after </a> sometimes doesn't play nice with formatting, so put it before </a>.

* If everything looks shipshape, hop over to the "moderated" sheet, and add a single "x" in column A. 

* Refresh the site's data.json file, by loading the following URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

data.json is refreshed every 5 minutes, on the :05s. 

### Updating Hospitals

Any edits should be done on "Form Responses 1," not on "moderated."

If a hospital has submitted repeat entries:

* Use the most complete / updated data.

* Remove "x" from Column A for all duplicates; do not delete them.

* Put a comment in the empty column A box to label it as a repeat. This will help other moderators know why it has been un-approved.

* Refresh the site's data.json file for changes to take effect, by loading the following URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata