## Data-quality procedure

### Summary of data flow: 

Entries from the Google Form appear in the "Form-Responses 1" sub-sheet, are made compliant with the schema by moderators, checked for data-quality, duplicates are handled. If the entry is ready to go live, an "x" is added to the "approved" column in the "moderated" sub-sheet.  If the entry is not yet ready to go live, or requires extra attention/discussion, a Google Sheets Comment is made on the "approved"-column cell, explaining the issue.

Entries are never deleted, and are referred to by their row numbers.

## More-detailed data flow: 

1. When the donation form is filled in, the **entered information appears at the bottom of the "Form-Responses 1" sub-Sheet**.

2. A **moderator looks at the entry, and makes it "ship-shape'**("standard form" is ambiguous, since we use a Google Form). The address is checked, formatted correctly, any small/unambiguous typos are corrected, capitalization correct.

3. The entry is **checked for duplication/updates** (presently done largely from memory). If a duplicate is suspected, search the Sheet for a very-unique substring of the hospital name, or for a unique substring of the entry's address. If the entry is a duplicate/update, see the duplicate-destiny below.

4. **Four possible destinies:**

* a) It is an **entirely new** hospital/recipient, and it is ready to go: Make an "x" in the "approved" column of the "moderated" sub-sheet. The entry is ready to go.

* b) It is a **duplicate/update** of an existing entry: If the entry is a duplicate, assess the new information to see if it is an update or augmentation of the currently-live entry. If the new entry is just better, approve the new one and un-approve the old one, leaving a comment on the old-"approved" cell like "Updated by 607".  If the new entry isn't as good as the old one, mark the new one with a comment in the "approved" cell like "Duplicates 302".

* c) It is **not a hospital/recipient**: Discussions are ongoing regarding ethics/directing PPE. Our policy thus-far has been permissive -- if either moderator thinks it is a yes, it is a yes.  Feel free to discuss on the #data Slack. If it is decided not to approve the entry, leave a Google Sheets Comment on the "approved" cell explaining why not/the issue at hand.

* d) It cannot be made "ship-shape", and is still **malformed**. Leave a comment in the "approved" cell quickly explaining the issue, like "Malformed", "cannot resolve address", etc.

5. When the entry is ready to go, load this URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata . The new entry will go live within 5 minutes.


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