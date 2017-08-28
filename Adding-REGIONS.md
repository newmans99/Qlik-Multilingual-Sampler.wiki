## Instructions for adding REGIONs (complete all steps for you changes to be merged)...
If you are providing a new REGION file (e.g., en-GB, fr-CA, etc...), start with the existing language file, if one does not exist, please create it first. Then follow the instructions below:

1. Duplicate the main language file, e.g. "MLjson_fr.json"
2. Rename the file with both the lower case 2 digit language identifier and the upper case 2 digit region identifier. e.g., "MLjson_fr-CA.json" for French Canadian.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all names:value pairs that will be the same as the primary language (these values will automatically be inherited from the language file).
5. For all remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file.

## Resources:
* JSON Validator: https://jsonlint.com
* XML Validator: https://www.w3schools.com/XML/xml_validator.asp