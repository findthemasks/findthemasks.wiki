If you are new to this process, please read the entire wiki in it's entirety before beginning to moderate data. 

⚠️ **Never delete an entry! Never delete a row!** They are referred to by their row numbers. ⚠️

<br>

# Data Flow
1. Entries from the [Donation Site Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfgCpK5coPVFC6rJrE7ZhimiZuDoEaL6fo6gYqxsN_FIpJZhg/viewform) appear in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507). This is the sub-sheet that collects all the raw data, and the data moderators edit to make the entries "Publication Ready".
2. The data from the Form-Responses 1 sub-sheet is used to populate the [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644), which is used to populate the live website. Only entries with an "x" placed in the "Approved" cell will be added to the site. Moderators only edit the "Approved" cells on this sheet. Do not edit any other column. 

<br> 

# Data Moderator Role
1. Data Moderators ensure data of each entry is "Publication Ready", which means it's compliant with the schema format and is high-quality before it is published to the site. This involves formatting and verifying addresses of donation sites, deduplicating entries, etc.
2. When an entry is ready to go live, add a data moderator will add an "x" to the "Approved" column in the [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644).  

Have questions as a moderator? Ask them in the Slack #data channel. 

***

<br>

# Detailed Data Procedure

When the [Donation Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfgCpK5coPVFC6rJrE7ZhimiZuDoEaL6fo6gYqxsN_FIpJZhg/viewform) is filled in, a new entry appear at the bottom of the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507). 

Each entry (added 3/24 and beyond) will indicate if it's a request to add a new donation site, update an existing donation site, or removing an existing donation site. Sections below outlines procedures for each. 

<br>

## Adding a new donation site
If Column I in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507) says "Add a new donation site", then: 

1. **Review data in the entry and make it "Publication-Ready"**, which means it's compliant with the schema format and is high-quality before it is published to the site. See [Entry Formatting section](https://github.com/r-pop/findthemasks/wiki/Data-Quality-Procedure#entry-formatting-publication-ready) below for details.

2. **Check entry for duplicates.** See [Finding Duplicate Entries section](https://github.com/r-pop/findthemasks/wiki/Data-Quality-Procedure#finding-duplicate-entries) below for details on how to find duplicates and determine the best way to update, augment or align data. 

3. **Approve entry to go-live.** If no duplicate entry is found & the entry is "Publication-Ready", then find the exact entry in [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644) and add an "x" to the "Approved" column on that sheet.

* If an entry is not ready to go live or requires extra attention/discussion, add a Google Sheets Comment on the associated "Approved" column cell in the [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644), explaining the issue. i.e. "Malformed", "Cannot resolve address" etc. 

4. **Pushing new entries to the website.** When the entry is ready to go, **load this URL**: [https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata](https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata). The new entry will go live within 5 minutes.

<br>

## Updating an existing donation site
If Column I in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507) says "Edit existing donation site", then 
1. Follow the procedure outlined in the [Finding Duplicate Entries section](https://github.com/r-pop/findthemasks/wiki/Data-Quality-Procedure#finding-duplicate-entries). 

<br>

## Removing an existing donation site
If Column I in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507) says "Remove existing donation site", then:

1. Find the exact entry in [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644) and remove the "x" from the "Approved" column for that entry. 
2. **Push updated entries to the website.** When the entry is ready to go, **load this URL**: [https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata](https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata). The new entry will go live within 5 minutes.

⚠️ **Never delete an entry! Never delete a row!** They are referred to by their row numbers. ⚠️

<br>

# Entry Formatting (Publication-Ready)
This step is important, as it ensures that the data is compliant with the schema format and is high-quality before it is published to the site. For each entry review the following: 

<br>

## Address
The "street address for dropoffs" will probably appear something like: "123 Somestreet, Sometown, WA 12345", "123 Somestreet", etc.  

We need to format the address to look like: 

123 Somestreet<br>
Sometown WA 12345

1. Google-search for the existing address snippet, often including part of the Recipient's name, to verify that the address makes sense and to pick up the correct city/zip.
2. Paste the necessary updates into the address field (being certain that the street address is absolutely unchanged). Tip: to line-break within a Google Sheets cell, use Ctrl+Enter.

In the "City" field: 
* For New York City locations, specify the borough as well as the city - ie "New York - Bronx" or "New York - Manhattan"
* Make sure there are no extra spaces after the city name. With our current script, differences in extra spaces around the same city name will cause the script to create a new listing for the same city.
* Check for proper capitalization of the city name.

### Q: What do I do with residential addresses?
Answer: These often appear to be employees and doctors. We generally leave them in. Add "Residential" to the Drop-off instructions. 

<br>

## Hospital/Clinic Name
* Ensure that the name is the full name for the hospital/clinic. 

### Q: What if it is **not a hospital/recipient**? 
Answer: Discussions are ongoing regarding ethics/directing PPE. Our policy thus-far has been permissive -- if either moderator thinks it is a yes, it is a yes.  Feel free to discuss on the #data Slack. If it is decided not to approve the entry, leave a Google Sheets Comment on the "approved" cell explaining why not/the issue at hand. See more details in the [What entities qualify as recipients? section](https://github.com/r-pop/findthemasks/wiki/Data-Quality-Procedure#what-entities-qualify-as-recipients). 

<br>

## Drop-off Instructions
* If there is a link in the instructions, convert plain text to a clickable link by formatting it using `<a href="www.url.com"` tags. Tip: A period after `</a>` sometimes doesn't play nice with formatting, so put it before `</a>`.
* Check the contributed text for unmistakable errors, capitalize any necessary capitalization, etc. 

### Q: What do I do when the drop-off instructions field is empty?
Answer: Leave it empty.

<br>

# Finding Duplicate Entries
*NOTE: There is currently a new way being developed to ease this process. Once that's finalized, this section will need to be updated.*

1. Search the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507) for a unique substring of the recipient name, address or other unique identifier to look for duplicates.
2. Compare the data for the duplicate entries to determine if you need to augment or update which entry is live.
* If the new entry's information is better than the previous entry, then 
   * find the new entry in [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644)
   * add an "x" to the "Approved" column for the new entry
   * remove the "x" from the previous entry
   * leave the following comment on the previous entry's approved cell: "Superseded by [ROW #]"

* If the previous entry's information is better than the new entry, then
   * find the new entry in [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644)
   * leave the "Approved" column for the new entry blank
   * leave the following comment on the previous entry's approved cell: "Duplicate of [ROW #]" 

### Q: What if the duplicate entries have different drop off addresses? (and neither record seems to have better info than the other)
Answer: Combine the information and surface both addresses in the entry that's Approved. See Row 1155 for example. 

<br>

# What entities qualify as recipients?

Any moderator will quickly encounter entries where it is unclear whether or not a recipient needs PPE more than an emergency room or ICU. At present, our guidelines are very permissive. They may change as we get guidance from medical professionals. 

Our **no delete** policy means that the status of entries can always be revisited.

Until we develop more-nuanced guidelines, we must rely on moderators' judgement. A useful guideline may be "will this recipient have significant contact with patients?"

If you're vexed, please ask the on the #data Slack channel for extra opinions.  If everyone is vexed, then the answer is "yes" -- the entry should be included.

* **Dentists:** If the clinic is continuing emergency procedures, then approve. Check their website for info, or call the clinic to verify. 


<br>

# Coordinating between moderators

1. If another editor has click-focus on a cell, don't edit it unless they have left it untouched for more than 3 minutes.

2. If you are co-editing large blocks of backlog, call out your blocks on the #data Slack.  Saying "I'm entering rows 800-815" will help. No need to call out blocks longer than 15 at a time.

3. If you are co-editing with one other moderator on entries that are streaming in, let one address the backlog from the top, while the other jumps to the most-recent entry and work upward.

<br>

# Moderator Shift Scheduling

Once we are caught up on our backlog, we are interested in having volunteers to update new entries as they come in. Feel free to sign up for 4-hour blocks. The United States still mostly sleeps at night, so it is okay to let the night-time (~midnight-5 am Pacific) go unmoderated for now.

Shifts (all times Pacific), need two at each time:

Wednesday 3/25 0500-0900:

Wednesday 3/25 0900-1200:

Wednesday 3/25 1200-1500:

Wednesday 3/25 1500-1800:

Wednesday 3/25 1800-2100:

Wednesday 3/25 2100-0000:

<br>

# Using the Dupe Addresses and Dupe Names Sheet-tab tools

Removing duplicates and updating entries is time-consuming work -- our amazing devs worked up a SQL query that detects a lot of them for us. They work as follows:

IF 2+ entries have an exact-address (or name) match AND they are approved, then they will appear at the top of the Dupe Addresses (Names) Google Sheet tabs.

When a dupe is identified, Ctrl+F search for the address within the "moderated" tab to learn about the duplicated entries. Searching for the street-address alone can sometimes turn up more dupes. 

Address the dupe as usual. Remove the "approved" "x" as the final step, so that the dupe-detector can help moderators come back if the dupe isn't fully addressed.

<br>

# "Quick And Dirty" Moderator Role

This is a fun one, and the role in which we start our new moderators. You get to help hospitals and other recipients get listed for donations immediately. The goal is to get most entries up quickly.

1. New recipients will appear at the bottom of the Form Responses Google Sheet-tab.

2. Look at their address (Column C, as of 1322, 3/25) and the auto-generated address (Column N, as of 1322 3/25). If there is no auto-generated address, wait for one to appear. A script will do it for you.

3. If the auto-generated address looks correct/plausible, copy the auto-generated address and paste it into the "drop-off address" column (Column C, as of 1322 3/25). Be **certain** that you are copying/pasting the right one! If the original address-information is lost here, we will lose that information forever (we're working on a fix to make that safer). If important information is going to be lost ("Service Center", "At curb", etc.), add that information to the "Drop-off description" before pasting in the auto-generated address.

4. Switch to the "moderated" Google-Sheet tab. 

5. Write/paste "Q&D Only" into the "residence" column (Column C, as of 1335 3/25 - we'll change the name/guidance soon). 

6. Now, we'll need your judgement. If the recipient looks like a clear candidate for PPE (Hospitals, medical centers, EMS, doctor's office, etc.), place an "x" in the "Approved" column (Column A). Other moderators will handle the subtle cases.  If you're not sure, don't approve them. We want to get the bulk of them up fast.

7. Publish the entry by loading the magic URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

8. You're done. The site will go live at findthemasks.com within 5 minutes, and donors can get PPE to the recipients.

_If you have extra time_, feel free to work upward from the bottom and correct simple capitalization/spelling errors in entries, especially in the name of the institution.  Don't worry about duplicate entries -- handle them as usual. De-duplicating moderators will handle them, too.

Please **do** keep an eye on #data Slack, to see if we need to stop publishing (sometimes the devs ask us to stop) and to watch/learn-from the more-experienced moderators -- that'll be you, soon.


# Remove/Update Moderator Role

In this role, you'll be trying to keep our listings up to date. On ~3/24, we added a new question for our recipients, asking whether they were requesting a new listing, an updated listing, or that existing listings be removed.

Scan the relevant Column in Form Responses 1 (Column I, at 2:10pm, 3/25) for "Edit an existing site" or "Remove an existing site". When you find a row with one of them, do the following:

**Remove an existing site**: Search the "moderated" sheet for all entries above the "remove" entry. If any have an "x" in the "approve" column (A), remove the "x", and leave a Google Sheet comment referencing the removal entry. "Removed by request 1155".  If the removal request has been approved with an "x", remove the "x" and leave the comment "removal request".

** Edit an existing site **: Search the "moderated" sheet for the relevant institution in entries above the "update" entry. Remove the approval "x" for any older entries, and leave a Google Sheet comment referencing the new entry, i.e.  "Updated by request 1155".  If it seems prudent to include information in older entries in the new, updated entry, add that information to the entry on the Form Responses sheet. 

If you have questions, ask on #data Slack. We are there for you.  First, do no harm, here. 


## Data Cleanup Moderator Role

This is the primary role for moderators. Prioritizing recent changes (Q&D entries, for example)







# Useful Links: 

The Sheet: https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/

The magic server-calling URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

Onboarding presentation: https://docs.google.com/presentation/d/1-bGxxrCYb75wtYTwKexqDj-ZGRuGDLK0AJxDvdnARIw/edit#slide=id.g71f8891037_0_25

The data mod slack: https://join.slack.com/t/findthemasks/shared_invite/zt-czdjjznp-p8~9oKuXtV_gn7wEBZGGoA


 <!-- 
### Updating Recipients

Any edits should be done on "Form Responses 1," not on "moderated."

If a Recipient has submitted repeat entries:

* Use the most complete / updated data.

* Remove "x" from Column A for all duplicates; do not delete them.

* Put a comment in the empty column A box to label it as a repeat. This will help other moderators know why it has been un-approved.

* Refresh the site's data.json file for changes to take effect, by loading the following URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata -->