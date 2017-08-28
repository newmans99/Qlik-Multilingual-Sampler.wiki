## Instructions for adding REGIONs (complete all steps for you changes to be merged)...
If you are creating a new REGION translation (e.g., en-GB, fr-CA, etc...), start with an existing language strings translation (e.g., en, fr, etc...), if one does not exist, please follow the instructions for (adding a new language)[./Adding-languages] create it first. 

You need to make the same language string modifications in three different locations. First the database (excel) table; Second, in a JSON file; and Finally, in a RESX file.


1. Duplicate the main language file, e.g. "MLjson_fr.json"
2. Rename the file with both the lower case 2 digit language identifier and the upper case 2 digit region identifier. e.g., "MLjson_fr-CA.json" for French Canadian.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all names:value pairs that will be the same as the primary language (these values will automatically be inherited from the language file).
5. For all remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file.



#### Database
1. Using Excel, open the ".\data\OrdersData.xls" file.
2. On the UI_Strings tab, copy the "StringID, StringValue, and BCP47" data from the desired language (e.g., fr) BCP47 rows.
3. Paste those values to the bottom of the table.
4. Remove all rows that will be the same as the primary language (these values will automatically be inherited from the primary language).
5. Provide the translation for all remaining StringValue columns and update the BCP47 value based on the IETF language-REGION standard (e.g., fr-CA or fr-FR).

#### Resource Files: JSON
1. Duplicate the primary language language file (e.g., ".\strings\MLjson_fr.json") and edit in your favorite text editor.
2. Name the file with the lower case 2 digit language identifier and upper case REGION identifier. e.g., "MLjson_fr-CA.json" for French Canadian.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all name:value pairs that will be the same as the primary language (these values will automatically be inherited from the primary language).
5. For remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
6. Save the file.

#### Resource Files: RESX
Complete all of the steps again, using the steps above but changing "MLjson" to "MLresx" and ".json" to ".resx". Make sure that you use the XML validator in the resource section below.



## Resources:
* JSON Validator: https://jsonlint.com
* XML Validator: https://www.w3schools.com/XML/xml_validator.asp