#findthemasks is using Smartling's translation platform and [Github Integration](https://help.smartling.com/hc/en-us/articles/360008152513-GitHub-Connector-Overview) to facilitate translations of `public/i18n/en.json`. The Smartling integration allows us to export English strings from the GitHub repo and then receive them back translated.

**Jump to:**
<br>[Developer Workflow](https://github.com/findthemasks/findthemasks/wiki/Translation-Process#developer-workflow)
<br>[Translation Workflow](https://github.com/findthemasks/findthemasks/wiki/Translation-Process#translator-workflow)
<br>[Adding a New Language](https://github.com/findthemasks/findthemasks/wiki/Translation-Process#adding-a-new-language)
<br>[What about Google Forms?](https://github.com/findthemasks/findthemasks/wiki/Translation-Process#google-forms)

### Developer Workflow
1. Changing strings

As you make changes to strings while adding a feature or fixing a bug, update them in `public/i18n/en.json`, and then push a branch and open a PR to master. You can also add a description of the string in `public/i18n/qqq.json`.

Any copy changes should only be made in the `public/i18n/en.json` file and no changes should be made directly to any other language JSON files.

Any changes that are made will be immediately visible to every country site that uses that string. Be very careful about adding a US-specific call to action in a section that is used in every country. For country-specific strings, use country-specific partials in handlebars (TODO: Docs on country-specific partials).

Any changes directly in the HTML will likely not be reflected on the main website since any content within an HTML tag that has the `i18n` class and a `data-i18n="string-key"` attribute will be replaced using JS on page load. The HTML only exists as fallback text in case the JS fails (e.g. user has JS disabled).

For an example of this see [this PR](https://github.com/findthemasks/findthemasks/pull/506)

2. Smartling Import / Export

As soon as you open the PR, Smartling will automatically import the strings, use Google Translate to machine translate them, and then push a new branch to this repo with new versions of all the target language files, e.g. `fr.json`, `de.json`, `it.json`.

This should all happen within 5-10 minutes, be patient and wait for the translations to come back before merging.

For an example of this see [this PR](https://github.com/findthemasks/findthemasks/pull/507)

**If you do not have collaborator access, please ask for it. Smartling  will not import translations from PRs you submit from a fork.**

3. Adding the translations

You can merge the PR that Smartling opens into your branch before merging to master. Make sure you review the PR, the translations that come back are from Google Translate so pay extra attention to make sure the translations won't break the layout (e.g. HTML tags are different). This should rarely happen but if it does don't merge it in and post a question in #i18n.

### Inviting translators to Smartling
1. Click on "Team" under The "Account Settings" dropdown. [Image](https://drive.google.com/open?id=1uFacgN39GSfvY-n1hWQhJTmmHv_3kaPR)
1. Click on "Add User." (Image)[https://drive.google.com/open?id=13NZuOcOjivmH48iQXlOYh9fb1Ykfetnn]
1. Select "Translation Resource" and fill out the translator's email. [Image](https://drive.google.com/open?id=1usCGaJP7N5wdZ-3oKw7HeJr8j5VpVLzh)
1. Click on the card with the newly added translator. To ensure the invite is delivered click on "Resend invite" and resend it. We've sometimes noticed a bug with the email here. [Card](https://drive.google.com/open?id=1O9jtQlbWQjnrkig2vEk4FpcjMZU3-AkV) [Resend Invite](https://drive.google.com/open?id=15XXIgQdTT8Ocx_KIzy0rNHZSwvy2ryYg)
1. Click on "Add Assignment." [Image](https://drive.google.com/open?id=1TPJXlvIAmZBCGToRe1hM2jlLj3ctwB3L)
1. Select the translator's language pairs, the #findthemasks project default workflow, and all workflow steps. Then click "Add Assignment" and then "Save Changes." [Language Pairs](https://drive.google.com/open?id=1gUywqK2O18a-lYLSuTKGx20GAAmql_--) [Workflow Step](https://drive.google.com/open?id=182B7kPpXeueMnhHoWnyTV44ze1oB9yTq)[Workflow] (https://drive.google.com/open?id=160fUqDCh6ThWU6DIWX-8nzVFgFaZ5H_x)

### Translator workflow
1. If you would like to join as a translator please send your email address to someone in the #i18n slack channel and they can invite you to the Smartling translation platform. Once you've received the email, sign up and you will be redirected to the project's dashboard.
1. This presentation will walk you through how to work within Smartling:  https://docs.google.com/presentation/u/1/d/1p2PjanY-wCEfwLgx9eF3ie1kzu5I8BNgst5_fvhjRZQ/edit?usp=sharing
1. All new strings are automatically machine translated and published back to this repo. Translators can access strings in the "Published" state and can review and make changes there. As soon as they re-save the strings, Smartling will automatically open a new PR to this repo.

### Adding a new language
1. Contact the #i18n slack channel if you would like to add a new language. Someone with Account Owner permissions will need to add the language. They also need to update the custom locale codes to downcase the locale. By default Smartling will save files as "fr-FR", use a custom locale code to save it as "fr-fr".
1. The account owner will then "Authorize" the strings and they will automatically be machine translated to start. A PR with the strings for the new language will be opened.
1. Merge the PR with the updated JSON file for the new language into master.
1. Create a new branch and update `public/i18n.js` with the locale code and path to the newly created JSON file.

### Google Forms

**Google Forms are not translated using the Smartling platform**. Essentially we must translate this ourselves. Please ask for help on #i18n and #languages. 
Unfortunately, the manual workflow is as follows:
1. Make your new edit/change/addition in one Form.
2. Manually copy/paste translations (Google translate or your own skills) to align all versions of the Google Form.
3. Manually copy/paste values into the Merge Config, and any filters that might use them.
4. For Form sections such as "accepted items", "open packages?", "org types", and "request type" make sure that these are aligned in all three areas as they will get translated for the data mods in Sheets.

For all other sections you can change copy however you'd like without impacting translations or filters on findthemasks.com. If you have questions please ask in Slack.
**If you need help clarifying a medical term in on our supported languages, message #i18n and #language for help.**
_e.g.,_ we don't want "gowns" to become "dress" in another language :)