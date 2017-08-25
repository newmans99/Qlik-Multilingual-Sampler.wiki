UNDER CONSTRUCTION.. Need to break up this page....




## Introduction
This sampler is designed to showcase how to build a multi-language application in Qlik Sense.

The sampler supports the most frequent ways to bring data from existing systems into Qlik. These methods include Database Tables (via Excel example DB), and Resource files (including .JSON & .RESX). 

In order to show all of these methods, when adding a new language to this sample application, please make sure to update all of the data sources so that the sampler will work for all users. Here are the instructions on how to do this. After updating the language resource files, a couple of changes to the Qlik Sense Application has to change as well.

## Before making any additions...
Make sure you are familiar with the BCP47 specification. In particular the sampler leverages the following language tags: language[-REGION[-Variant]]. Where:
* language is the primary language as specified by ISO 639, and is always two digits in lower case. 
* REGION (optional) is the language region (or dialect) specified by ISO 3166, and is always two digits in upper case.
* Variant (optional) is a variant, for support of tenant or department specific strings, which can be any string in mixed case.

For example, en (for English), en-GB (for English, Great Britain region), and en-GB-Tenant2358 (for a variant of English - British speaking Tenant 2358).

For more details on the language-REGION-Variant, please see the resources at the bottom of this page.

## Instructions for adding languages (complete all steps for you changes to be merged)...

Database Tables: Using Excel, open the ".\data\OrdersData.xls" file.
If you are adding a new language (EN, FR, PT, etc...) do the following:
<br>
1. On the Sector/Industry tabs, add a new column with the suffix "_XX" where XX = is the IETF language code for the language you are adding. Provide the translation for each row.
2. On the Product/Company tabs, copy the "en" rows for each of the IDs and paste them to the end of the table. Translate the Company/Product column values.
3. On the Language tab, add a new row for the language that you just added.

<br>
If you are providing a new language, REGION, and/or Variant (tenant/dept), do the following:
1. on the UI_Strings tab, copy the "StringID, StringValue, and BCP47" data for the "default" BCP47 rows.
2. paste those values to the bottom of the table.
3. for REGION translations, remove any strings that will be inherited from the language BCP47.
4. for Variant (tenant/deptartment) translations, remove any strings that will be inherited from the language-REGION BCP47.
5. Provide the translation for the remaining StringValue columns and update the BCP47 value based on the IETF language-region standard (language, OR language-REGION, OR language-REGION-Variant).

**Resource Files: JSON**
If you are providing a new language file (e.g, en, fr, etc...)...
1. Duplicate the "MLjson_default.json" file and edit in your favorite text editor.
2. Rename the file with the lower case 2 digit language identifier. e.g., "MLjson_ku.json" for Kurdish
3. Update the metadata section by appending your name, date, and language identifier.
4. For all name:value pairs, modify the second value (after the :, and inside the quotes) for each of the language strings.
5. Validate that the document is a well formed json file, without extra quotes, colons, comma, etc... (see validator link below)
6. Save the file.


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
* BCP47 - https://en.wikipedia.org/wiki/IETF_language_tag
* ISO 639 2 digit language Codes- https://en.wikipedia.org/wiki/ISO_639-1
* ISO 3166 2 digit REGION Codes- https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2
* JSON Validator: https://jsonlint.com
* XML Validator: https://www.w3schools.com/XML/xml_validator.asp