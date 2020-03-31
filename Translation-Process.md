#findthemasks is using Smartling's translation platform and [Github Integration](https://help.smartling.com/hc/en-us/articles/360008152513-GitHub-Connector-Overview) to facilitate translations of `public/i18n/en.json`.

### Developer workflow
1. As you make changes to strings while adding a feature or fixing a bug, update them in `public/i18n/en.json`, and then push a branch and open a PR to master. You can also add a description of the string in `public/i18n/qqq.json`.
1. As soon as you open the PR, Smartling will automatically import the strings, machine translate them, and then push a new branch to this repo with new versions of all the target language files, e.g. `fr.json`, `de.json`, `it.json`
1. You can merge the PR into your branch before merging to master.

### Translator workflow
1. If you would like to join as a translator please send your email address to someone in the #i18n slack channel and they can invite you to the Smartling translation platform. Once you've received the email, sign up and you will be redirected to the project's dashboard.
1. This presentation will walk you through how to work within Smartling:  https://docs.google.com/presentation/u/1/d/1p2PjanY-wCEfwLgx9eF3ie1kzu5I8BNgst5_fvhjRZQ/edit?usp=sharing
1. All new strings are automatically machine translated and published back to this repo. Translators can access strings in the "Published" state and can review and make changes there. As soon as they re-save the strings, Smartling will automatically open a new PR to this repo.

### Adding a new language
1. Contact the #i18n slack channel if you would like to add a new language. Someone with Account Owner permissions will need to add the language. They also need to update the custom locale codes to downcase the locale. By default Smartling will save files as "fr-FR", use a custom locale code to save it as "fr-fr".
1. The account owner will then "Authorize" the strings and they will automatically be machine translated to start. A PR with the strings for the new language will be opened.
1. Merge the PR with the updated JSON file for the new language into master.
1. Create a new branch and update `public/i18n.js` with the locale code and path to the newly created JSON file.
