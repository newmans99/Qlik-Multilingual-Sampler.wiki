

1. Duplicate the language-REGION language file that most closely matches the language, e.g. "MLjson_en-GB.json"
2. Rename the file with the lower case 2 digit language identifier, the upper case 2 digit region identifier and the mixed case Variant name. e.g., "MLjson_en-GB-Tenant234.json" for British speaking Tenant234 users.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all names:value pairs that will be the same as the language-REGION (these values will automatically be inherited from the language-REGION file).
5. For all remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file


## Instructions for adding Variants
If you are providing a new Variant translation (e.g., en-GB-Tenant234, fr-CA-Tenant234, en-GB-Finance, en-GB-HR...), start with the existing language-REGION translation (e.g., en-GB, fr-CA), if one does not exist, please follow the instructions for [adding a new REGION](./Adding-REGIONS) first. 

You need to make the same language string modifications in three different locations. First the database (excel) table; Second, in a JSON file; and Finally, in a RESX file.


#### Database
1. Using Excel, open the ".\data\OrdersData.xls" file.
2. On the UI_Strings tab, copy the "StringID, StringValue, and BCP47" data from the desired primary language-REGION (e.g., fr-CA) BCP47 rows.
3. Paste those values to the bottom of the table.
4. Remove all rows that will be the same as the parent language-REGION (these values will automatically be inherited from the parent language-REGION).
5. Provide the translation for all remaining StringValue columns and update the BCP47 value based on the IETF language-REGION-Variant standard (e.g., fr-CA-Tenant890, fr-CA-Tenant436, or fr-CA-Finance, fr-CA-HR).

#### Resource Files: JSON
1. Duplicate the primary language language file (e.g., ".\strings\MLjson_fr-CA.json") and edit in your favorite text editor.
2. Name the file with the lower case 2 digit language identifier, upper case REGION identifier, and mixed case Variant identifier. e.g., "MLjson_fr-CA-Tenant890.json" for the French Canadian Tenant890 user.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all name:value pairs that will be the same as the parent language-REGION (these values will automatically be inherited from the primary language-REGION).
5. For remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file.

#### Resource Files: RESX
1. Duplicate the primary language language file (e.g., ".\strings\MLresx_fr-CA.resx") and edit in your favorite text editor.
2. Name the file with the lower case 2 digit language identifier, upper case REGION identifier, and mixed case Variant identifier. e.g., "MLresx_fr-CA-Tenant890.resx" for the French Canadian Tenant890 user.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all name:value pairs that will be the same as the parent language-REGION (these values will automatically be inherited from the primary language-REGION).
5. For remaining name:value pairs, modify the value for each of the language strings.
6. Validate that the document is a well formed XML file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file.

#### Finishing up...
You can now add additional Variants by repeating the steps above, or if you are done adding Variants you can proceed to [Test & Submit](./Test-and-Submit-Pull-Request).


## Resources:
* JSON Validator: https://jsonlint.com
* XML Validator: https://www.w3schools.com/XML/xml_validator.asp