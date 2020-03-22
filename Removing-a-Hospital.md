To remove a hospital:

* Find the relevant row of the "moderation" sheet.

* Delete the "x" in column A.

* Refresh the site-data by loading: https://us-central1-findthemasks.cloudfunctions.net/reloadsheetdata

* Wait 5 minutes (refreshed just after the :05s).

* Verify that hospital has been removed from the site.

We never remove anything from "Form Responses 1". This way, if we need to bring the hospital back, we can simply re-enable the moderation "x".