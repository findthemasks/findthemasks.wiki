# Procedure Summary
This is a high-level summary of the most common flow, adding a new donation site. If you are new to this process, please read the entire wiki in it's entirety before beginning to moderate data.   

1. Entries from the [Donation Site Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfgCpK5coPVFC6rJrE7ZhimiZuDoEaL6fo6gYqxsN_FIpJZhg/viewform) appear in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507). New entries could be asking to add a new donation site, updating an existing donation site's info, or remove an existing site. The most common scenario is adding a new donation site. Steps 2-4 below give a summary of this procedure. See the Detailed Data Flow section below for details on updating & removing donation sites.
2. Data Moderators ensure data of each entry is "Publication Ready", which means it's compliant with the schema format and is high-quality before it is published to the site. This involves formatting and verifying addresses of donation sites, deduplicating entries, etc.
3. When an entry is ready to go live, add an "x" to the "Approved" column in the [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644).  
4. If an entry is not ready to go live or requires extra attention/discussion, add a Google Sheets Comment on the associated "Approved" column cell in the [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644), explaining the issue.

⚠️ **Never delete an entry!** They are referred to by their row numbers. **Never delete a row.**


***

# Detailed Data Procedure

When the [Donation Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfgCpK5coPVFC6rJrE7ZhimiZuDoEaL6fo6gYqxsN_FIpJZhg/viewform) is filled in, a new entry appear at the bottom of the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507). 

Each entry (posted 3/24 and beyond) will indicate if it's a request to add a new donation site, update an existing donation site, or removing an existing donation site.

## Adding a new donation site
1. A **moderator looks at the entry, and makes it "Publication-Ready"'**, which means it's compliant with the schema format and is high-quality before it is published to the site. See Entry Formatting below for details.

3. The entry is **checked for duplication/updates** (presently done largely from memory). If a duplicate is suspected, search the Sheet for a very-unique substring of the Recipient name, or for a unique substring of the entry's address. If the entry is a duplicate/update, see the duplicate-destiny below.

4. **Four possible destinies:**

* a) It is an **entirely new** Recipient, and it is ready to go: Make an "x" in the "approved" column of the "moderated" sub-sheet. The entry is ready to go.

* b) It is a **duplicate/update** of an existing entry: If the entry is a duplicate, assess the new information to see if it is an update or augmentation of the currently-live entry. If the new entry is just better, approve the new one and un-approve the old one, leaving a comment on the old-"approved" cell like "Updated by 607".  If the new entry isn't as good as the old one, mark the new one with a comment in the "approved" cell like "Duplicates 302".

* c) It is **not a hospital/recipient**: Discussions are ongoing regarding ethics/directing PPE. Our policy thus-far has been permissive -- if either moderator thinks it is a yes, it is a yes.  Feel free to discuss on the #data Slack. If it is decided not to approve the entry, leave a Google Sheets Comment on the "approved" cell explaining why not/the issue at hand.

* d) It cannot be made Publication-Ready, and is still **malformed**. Leave a comment in the "approved" cell quickly explaining the issue, like "Malformed", "cannot resolve address", etc.

5. When the entry is ready to go, **load this URL**: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata . The new entry will go live within 5 minutes.


### Entry Formatting (Publication-Ready)

* The address will probably appear something like: 

"123 Somestreet, Sometown, WA 12345", or just as "123 Somestreet".  We want to reformat it to look like

123 Somestreet

Sometown WA 12345

* Google-search for the existing address snippet, often including part of the Recipient's name, to verify that the address makes sense and to pick up the correct city/zip.

* Paste the necessary updates into the address field (being certain that the street address is absolutely unchanged). Tip: to line-break within a Google Sheets cell, use Ctrl+Enter.

* For New York City locations, specify the borough as well as the city in the "City" field - ie "New York - Bronx" or "New York - Manhattan"

* Check the remaining contributed text for unmistakable errors, capitalize any necessary capitalization, especially city-name.

* Make sure there are no extra spaces after the city name. With our current script, differences in extra spaces around the same city name will cause the script to create a new listing for the same city.

* If there is a link in the instructions, convert plain text to a clickable link by formatting it using <a href=" > tags. Note that a period after </a> sometimes doesn't play nice with formatting, so put it before </a>.

### What entities qualify as recipients?

Any moderator will quickly encounter entries where it is unclear whether or not a recipient needs PPE more than an emergency room or ICU. At present, our guidelines are very permissive. They may change as we get guidance from medical professionals. 

Our **no delete** policy means that the status of entries can always be revisited.

Until we develop more-nuanced guidelines, we must rely on moderators' judgement. A useful guideline may be "will this recipient have significant contact with patients?"

If you're vexed, please ask the on the #data Slack channel for extra opinions.  If everyone is vexed, then the answer is "yes" -- the entry should be included.

### Coordinating between moderators

1. If another editor has click-focus on a cell, don't edit it unless they have left it untouched for more than 3 minutes.

2. If you are co-editing large blocks of backlog, call out your blocks on the #data Slack.  Saying "I'm entering rows 800-815" will help. No need to call out blocks longer than 15 at a time.

3. If you are co-editing with one other moderator on entries that are streaming in, let one address the backlog from the top, while the other jumps to the most-recent entry and work upward.

### What do I do with?

#### Residential addresses?
These often appear to be employees and doctors. We generally leave them in. Add "Residential" to the Drop-off instructions. 

#### The drop-off instructions field is empty.

Leave it empty.


### Shift Scheduling

Once we are caught up on our backlog, we are interested in having volunteers to update new entries as they come in. Feel free to sign up for 4-hour blocks. The United States still mostly sleeps at night, so it is okay to let the night-time (~midnight-5 am Pacific) go unmoderated for now.

Shifts (all times Pacific), need two at each time:

Wednesday 3/25 0500-0900:

Wednesday 3/25 0900-1200:

Wednesday 3/25 1200-1500:

Wednesday 3/25 1500-1800:

Wednesday 3/25 1800-2100:

Wednesday 3/25 2100-0000:

## Useful Links: 

The Sheet: https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/

The magic server-calling URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

Onboarding presentation: https://docs.google.com/presentation/d/1-bGxxrCYb75wtYTwKexqDj-ZGRuGDLK0AJxDvdnARIw/edit#slide=id.g71f8891037_0_25


 <!-- 
### Updating Recipients

Any edits should be done on "Form Responses 1," not on "moderated."

If a Recipient has submitted repeat entries:

* Use the most complete / updated data.

* Remove "x" from Column A for all duplicates; do not delete them.

* Put a comment in the empty column A box to label it as a repeat. This will help other moderators know why it has been un-approved.

* Refresh the site's data.json file for changes to take effect, by loading the following URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata -->