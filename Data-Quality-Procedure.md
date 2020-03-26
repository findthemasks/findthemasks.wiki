If you are new to this process, please read the entire wiki before beginning to moderate data. 

⚠️ **Never delete an entry! Never delete a row!** They are referred to by their row numbers. ⚠️

<br>

# Data Flow
1. Entries from the [Donation Site Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfgCpK5coPVFC6rJrE7ZhimiZuDoEaL6fo6gYqxsN_FIpJZhg/viewform) appear in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507). This sub-sheet collects all the raw data. Data moderators edit the sheet to make the entries "Publication Ready".
2. Only entries with an "x" placed in the "Approved" cell will be added to the live website.

<br> 

# Moderator Roles:

We have four moderator roles, and many of us switch between them as needs arise.

1. **Quick-Moderators** watch the incoming Recipient list, and get most of them onto the website immediately.

2. **Data-Moderators** comb through the Sheet carefully, verifying the quality of entries, checking the entries for clarity, cleaning up formatting, and ensuring that only qualified Recipients are posted. Most of our time is spent data-moderating.

3. **Update/Removal-Moderators** respond quickly to requests for updates of listed information or to remove sites that no longer want donated PPE.

4. **De-duplication Moderators** remove duplicate and conflicting entries in our records.



# Quick-Moderator Role

This is a fun and easy role in which we start new moderators. You help hospitals and other recipients get listed for donations immediately. The goal is to get most entries up quickly.

1. New Recipients appear at the bottom of the Form Responses Google Sheet-tab.

2. When they appear, the "Final Address" field will be blank. A script will fill it in for you. This may take up to ten minutes. It is important to wait -- consistent computer-generated addresses help us to identify duplicates quickly.

3. Compare the "Final Address" field with the "Drop off address", "City", and "State". If they are consistent, then the Final Address is correct. If the Final Address is correct, but there is useful information ("Building B", "Attn: 7th floor", "Attn:Sherlock Holmes", etc.) add it to the "Drop-off instructions" field in a way that makes sense.

If the Final Address is inconsistent with the "street address for drop-offs", City, and State, adjust the Final Address to make it consistent. (Unlike past procedures, there is no longer any need to alter the original information.)

4. Put a Q (for "Quick") into the "Mod Status" column (Column C)

5. If the recipient looks like a clear candidate for PPE (Hospitals, medical centers, EMS, doctor's office, etc.), place an "x" in the "Approved" column (Column A). Other moderators will handle the subtle cases.  If you're not sure, don't approve them. We want to get obvious recipients up fast.

6. Publish the entry by loading this URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

7. You're done. The entry will go live at findthemasks.com within 5 minutes, and donors can get PPE to the Recipient.

Thanks to increasing automation, this role should feel really easy much of the time. It is mostly typing "Q" and "x".

_If you have extra time_, feel free to work upward from the bottom and correct simple capitalization/spelling errors in entries, in the Name, City, and Drop-off instructions. Don't worry about duplicate entries -- handle them as usual. De-duplicating moderators will handle them.

Please **do** keep an eye on #data Slack, to see if we need to stop publishing (sometimes the devs ask us to stop) and to watch/learn-from the more-experienced moderators.

<br>

<!--  # Data Moderator Role

1. Data Moderators ensure data in each entry is "Publication Ready", which means it is compliant with the schema format and is of high-quality. This involves formatting and verifying addresses of donation sites, deduplicating entries, etc.
2. When an entry is ready to go live, add a data moderator will add an "x" to the "Approved" column in the [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644).  

Have questions as a moderator? Ask them in the Slack #data channel. 

***
-->

# Data-Moderator Role

As a Data-Moderator, you're trying to make our data accurate and clear. A Quick-Moderator (or many people) will have already looked at each entry quickly. If they think it is most-likely a Recipient that should be listed, they have approved it with an "x" in the approval column. If not, they have left that field blank. Your job is to look more-carefully to see whether it should be included, and to make the entry as clear as we can.

If you have questions at any time, ask in the #data Slack channel, and other moderators will help you out!

1. **Google?** If you're not sure about the entry, Google the name and address to try to understand a little bit about the Recipient. Does it look legit? Is the address correct?

2. **Address** revisit the Final Address field. Does the formatting look correct? Does it point to the right place? Be skeptical. Adjust it if it needs adjusting. If the address looks like a residence, see the 'Categorize' step below.

3. **Clean** Clean up the formatting of the listing. Capitalization, punctuation. Feel free to add structure and line-breaks (Ctrl+Enter) to the Drop-off instructions. If instructions are vague, make them clear to the extent that you can. If you are unsure, don't make a change to an instruction.

4. **Link**: If the entry includes a URL, format it nicely with <a href=URLGoesHere>Descriptive Text</a> 

5. **Needs**: Have a look at their PPE needs. Clean up capitalization, punctuation. Add clarity where you can, but only if you are sure.

6. **Categorize**: We have just added a new field (Column O as of 3 am 3/26) to help us categorize Recipients. As of 3 am on 3/26, the options are Hospital, Outpatient Clinic, Skilled Nursing Facility, Ambulatory Surgical Center, Doctor's Office, Rehab Facility, Mental Health, Addiction Facility, Pharmacy, Dentist, Emergency Medical Services, and Public Health Facility.  If the name of the Recipient is an institution, but the address is a residence, append "- Residence", like "Outpatient Clinic - Residence".  If none of these options apply, write Other.

Form entries, beginning 3/26, ask the Recipient to categorize themselves. We have not yet gotten guidance as to what to do if the Category doesn't match reality. If that happens, place a "C" in the Mod Status column.

7. **Approve**: This is the most-important job of the Data-Moderator. See "What entities qualify as recipients?" below for our guidelines (we define it in only one place, so there is never confusion).  In FindTheMaps-data, we err on the side of permission; we would rather be slightly too-broad with PPE than too-narrow.

If the Recipient qualifies, which will be the vast majority of Recipients, place an "x" in the Approved column.  If not, remove any "x" that may be present and leave a Google Sheet comment in the cell explaining your reasoning.  Ask in #data Slack if you have questions -- we are happy to help.  

8. **De-Q**  If there is a "Q" in the Mod-Status column for the entry, remove the Q. 

9. You're **done** with the entry! Thank you! Probabilistic-PPE is on its way to the recipient. Reload the Publish URL (see bottom of this Wiki) to publish it immediately if you wish.

<!--
<br>

# Detailed Data Procedure

When the [Donation Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfgCpK5coPVFC6rJrE7ZhimiZuDoEaL6fo6gYqxsN_FIpJZhg/viewform) is filled in, a new entry appears at the bottom of the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507). 

Each entry (added 3/24 and beyond) will indicate if it is a request to add a new donation site, update an existing donation site, or remove an existing donation site. Sections below outline procedures for each. 

<br>

## Adding a new donation site
If Column I in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507) says "Add a new donation site", then: 

1. **Review data in the entry and make it "Publication-Ready"**, which means it's compliant with the schema format and is high-quality before it is published to the site. See [Entry Formatting section](https://github.com/r-pop/findthemasks/wiki/Data-Quality-Procedure#entry-formatting-publication-ready) below for details.

2. **Check entry for duplicates.** See [Finding Duplicate Entries section](https://github.com/r-pop/findthemasks/wiki/Data-Quality-Procedure#finding-duplicate-entries) below for details on how to find duplicates and determine the best way to update, augment or align data. 

3. **Approve entry to go-live.** If no duplicate entry is found & the entry is "Publication-Ready", then add an "x" to the "Approved" column on that sheet.

* If an entry is not ready to go live or requires extra attention/discussion, add a Google Sheets Comment on the associated "Approved" column cell explaining the issue. i.e. "Malformed", "Cannot resolve address" etc. 

4. **Pushing new entries to the website.** When the entry is ready to go, **load this URL**: [https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata](https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata). The new entry will go live within 5 minutes.

<br>-->

# Update/Removal-Moderator role

These instructions are partially obsolete, as of 3/26. We will update them on 3/26.


## Updating an existing donation site
If Column I in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507) says "Edit existing donation site", then 
1. Follow the procedure outlined in the [Finding Duplicate Entries section](https://github.com/r-pop/findthemasks/wiki/Data-Quality-Procedure#finding-duplicate-entries). 

<br>

## Removing an existing donation site
If Column I in the [Form-Responses 1 sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=2027792507) says "Remove existing donation site", then:

1. Find the exact entry in [Moderated sub-sheet](https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/edit#gid=904392644) and remove the "x" from the "Approved" column for that entry. 
2. **Push updated entries to the website.** When the entry is ready to go, **load this URL**: [https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata](https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata). The new entry will go live within 5 minutes.

⚠️ **Never delete an entry! Never delete a row!** Entries are referred to by their row numbers. ⚠️

<br>

# Entry Formatting (Publication-Ready)
This step is important, as it ensures that the data are compliant with the schema format and are high-quality before being published to the site. For each entry review the following: 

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

Moderators will encounter entries where it is unclear whether or not a recipient needs PPE more than an emergency room or ICU. At present, our guidelines are very permissive. They may change as we get guidance from medical professionals. 

Our **no delete** policy means that the status of entries can always be revisited.

Until we develop more-nuanced guidelines, we must rely on moderators' judgement. A useful guideline may be "will this recipient have significant contact with patients?"

If you're vexed, please ask the on the #data Slack channel for extra opinions.  If everyone is vexed, then the answer is "yes" -- the entry should be included.

* **Dentists:** If the clinic is continuing emergency procedures, then approve. Check their website for info, or call the clinic to verify. 


<br>

# Coordinating between moderators

1. If another editor has click-focus on a cell, don't edit it unless they have left it untouched for more than 3 minutes.

2. If you are co-editing large blocks of backlog, call out your blocks on the #data Slack.  Saying "I'm entering rows 800-815" will help. No need to call out blocks longer than 15 at a time.

3. If you are co-editing with one other moderator on entries that are streaming in, let one address the backlog from the top, while the other jumps to the most-recent entry and work upward.

<-- <br>

# Moderator Shift Scheduling

Once we are caught up on our backlog, we are interested in having volunteers to update new entries as they come in. Feel free to sign up for 4-hour blocks. The United States still mostly sleeps at night, so it is okay to let the night-time (~midnight-5 am Pacific) go unmoderated for now. -->

<br>

# Using the Dupe Addresses and Dupe Names Sheet-tab tools

Removing duplicates and updating entries is time-consuming work -- our amazing devs worked up a SQL query that detects a lot of them for us. They work as follows:

IF 2+ entries have an exact-address (or name) match AND they are approved, then they will appear at the top of the Dupe Addresses (Names) Google Sheet tabs.

When a dupe is identified, Ctrl+F search for the address within the "moderated" tab to learn about the duplicated entries. Searching for the street-address alone can sometimes turn up more dupes. 

Address the dupe as usual. Remove the "approved" "x" as the final step, so that the dupe-detector can help moderators come back if the dupe isn't fully addressed.

<br>




# Remove/Update Moderator Role

In this role, you help to keep our listings up to date. On ~3/24, we added a new question for our recipients, asking whether they were requesting a new listing, an updated listing, or that existing listings be removed.

Scan the relevant Column in Form Responses 1 (Column I, at 2:10pm, 3/25) for "Edit an existing site" or "Remove an existing site". When you find a row with one of them, do the following:

**Remove an existing site**: Search the "moderated" sheet for all entries above the "remove" entry. If any have an "x" in the "approve" column (A), remove the "x", and leave a Google Sheet comment referencing the removal entry. "Removed by request 1155".  If the removal request has been approved with an "x", remove the "x" and leave the comment "removal request".

** Edit an existing site **: Search the "moderated" sheet for the relevant institution in entries above the "update" entry. Remove the approval "x" for any older entries, and leave a Google Sheet comment referencing the new entry, i.e.  "Updated by request 1155".  If it seems prudent to include information in older entries in the new, updated entry, add that information to the entry on the Form Responses sheet. 

If you have questions, ask on #data Slack. We are there for you.  First, do no harm, here. 


## Data Cleanup Moderator Role

This is the primary role for moderators. Prioritizing recent changes (Q&D entries, for example)







# Useful Links: 

The Sheet: https://docs.google.com/spreadsheets/d/1GwP7Ly6iaqgcms0T80QGCNW4y2gJ7tzVND2CktFqnXM/

Publish URL: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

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