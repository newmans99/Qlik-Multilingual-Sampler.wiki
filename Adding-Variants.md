## Instructions for adding Variants (complete all steps for you changes to be merged)...
If you are providing a new Variant en-GB-Tenant234, fr-CA-Tenant234, en-GB-Finance, en-GB-HR...), start with the existing language-REGION file, if one does not exist, please create it first. Then follow the instructions below:

1. Duplicate the language-REGION language file that most closely matches the language, e.g. "MLjson_en-GB.json"
2. Rename the file with the lower case 2 digit language identifier, the upper case 2 digit region identifier and the mixed case Variant name. e.g., "MLjson_en-GB-Tenant234.json" for British speaking Tenant234 users.
3. Update the metadata section by appending your name, date, and language identifier.
4. Remove all names:value pairs that will be the same as the language-REGION (these values will automatically be inherited from the language-REGION file).
5. For all remaining name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
6. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
7. Save the file.

## Resources:
* JSON Validator: https://jsonlint.com
* XML Validator: https://www.w3schools.com/XML/xml_validator.asp