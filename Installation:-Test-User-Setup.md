## Test User Preferences
These implementation steps allow you to assign groups to a user profile so that you can test logging in as different users.

## Requirements
* Qlik Sense Server (does not work with Desktop) Sept/2017 Release or higher.
* Access to QMC, to update modify User Directory Connectors.
* Already completed the [Basic Installations](https://github.com/newmans99/Qlik-Multilingual-Sampler/wiki/Installation:-Basic) steps.
* Microsoft Excel 64bit ODBC Driver Installed [Download](https://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=13255). NOTE: If you have to install the driver, you may have to restart the server before setting up the UDC.
* Ability to add users to your Operating System.

## Steps
**Setup Qlik Sense UDC:**
1. From Qlik Sense QMC > User directory connectors...
2. Create New Connector, Type = Excel (ODBC)
3. NAME: "Excel UDC"
4. SYNC USER DATA FOR EXISTING USERS - Uncheck
5. USER DIRECTORY NAME: [Provide your user directory name] - Check out "QMC > Users" to see what yours is
6. USER TABLE NAME: [Users$]
7. ATTRIBUTES TABLE NAME: [Attributes$]
8. VISIBLE CONNECTION STRING: DRIVER={Microsoft Excel Driver (*.xls, *.xlsx, *.xlsm, *.xlsb)};DBQ=Your_Unzip_Path\data\UsersUDC.xlsx
9. Press Apply

**Setup Users:**
1. In Excel, open the "Your_Unzip_Path\data\UsersUDC.xlsx"
2. In Windows, use "Local Users and Groups" application to add users.
3. Create a new user, for each user in the Excel file (suggestion: make password as as userid for testing purposes). Make sure to uncheck "must change password", and check "password never expires".

**Update and publish application:**
1. Using your favorite text editor, open "Your_Unzip_Path\app\loadscripts\SECTION_ACCESS.qvs"
2. Comment out the following lines: 52, 53
3. Uncomment out the following lines: 55, 68
4. Save the file.
5. From Qlik Sense Hub > My Work, Open the "Multilingual & Multi Tenant-Department Sampler"
6. Using the Navigation Menu, select "Data Load Editor" to edit the Load Script
7. Reload application
8. From Qlik Sense QMC > Apps...
9. Publish the "Multilingual & Multi Tenant-Department Sampler" app to a stream available to your users (probably Everyone).

**Test Setup:**
1. Open your Qlik Sense URL
2. Log in as each user created above
3. From the Stream, open the "Multilingual & Multi Tenant-Department Sampler"
4. Navigate to the first sheet and see that it is in the user's preferred language.

## Next Steps
You have completed the final installation steps. You can now freely [add/update languages](https://github.com/newmans99/Qlik-Multilingual-Sampler/wiki/How-to-add-more-languages-to-this-Sampler) and explore the application.