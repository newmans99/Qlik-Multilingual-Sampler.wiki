## A
If you are providing a new REGION file (e.g., en-GB, fr-CA, etc...)...
1. Duplicate the main language file, e.g. "MLjson_fr.json"
2. Rename the file with both the lower case 2 digit language identifier and the upper case 2 digit region identifier. e.g., "MLjson_fr-CA.json" for French Canadian.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all names:value pairs that will be the same as the primary language (these values will automatically be inherited from the language file).
5. For all remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file.

If you are providing a new Variant file (e.g., en-GB-Tenant234, fr-CA-Tenant234, en-GB-Finance, en-GB-HR...)
1. Duplicate the REGION language file that most closely matches the language, e.g. "MLjson_en-GB.json"
2. Rename the file with the lower case 2 digit language identifier, the upper case 2 digit region identifier and the mixed case Variant name. e.g., "MLjson_en-GB-Tenant234.json" for British speaking Tenant234 users.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all names:value pairs that will be the same as the REGION (these values will automatically be inherited from the language-REGION file).
5. For all remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file.

**Resource Files: RESX**
Complete all of the steps again, using the steps above but changing "MLjson" to "MLresx" and ".json" to ".resx". Make sure that you use the XML validator in the resource section below.

## Update the Qlik Sense Application
After updating all of the language file, complete the following steps:

1. In Data Manager, add any new language to the Industry/Sector tables.
2. Run the load script for each of the following...
a. JSON
b. RESX
c. Database
3. Verify that the main sheet changes on language selections.
4. Review the Data Explorer sheet - Ensure that both tables work correctly.
5. Review the Language String Explorer sheet - Ensure that you language/REGION/Variant strings were correctly brought in.
6. Review the Language Section Access sheet - Ensure that the group hierarchy is accurate for your language/REGION/Variant.
7. Export the Application and add to the .\app folder of this project.

## Final step...
Submit a PULL request and one of the project owners will review and accept/reject your pull request (with comments).

## Resources:
* JSON Validator: https://jsonlint.com
* XML Validator: https://www.w3schools.com/XML/xml_validator.asp