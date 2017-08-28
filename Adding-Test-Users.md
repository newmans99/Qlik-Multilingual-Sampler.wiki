## Instructions for adding Users
After adding/changing language files, you can add test users to the sampler for others to test your language attributes.

#### User Attributes File for UDC
1. Using Excel, open the ".\data\UsersUDC.xls" file.
2. On the Users tab, add a row with a userid (no spaces in the userid) and a name (in the local language).
3. On the Attributes tab, copy the bottom row and paste it into the first empty row.
4. Column A, should be a formula pointing to your userid (on the Users) tab.
5. Column B, should remain as "Group".
6. Column C, should contain the user's BCP57 language preference.
7. Repeat steps 2-6 for any number of users for your language, language-REGION, and language-REGION-Variant test users. 
7. Save the file.

#### Finishing up...
If you are done adding translations/users you can proceed to [Test & Submit](./Test-and-Submit-Pull-Request).
