## Update the Qlik Sense Application
After updating all of the language file, complete the following steps:

### When adding top level languages (e.g., en, fr, etc...) 
1. If you added languages (en, fr, etc...) to the database tables. In Data Manager, add any new language to the Industry/Sector tables.

## For all changes/additions (languages, REGIONs, and Variants)
1. Run the load script for each load script methods (JSON, RESX, DB) by... and test the following:
3. Verify that the main sheet changes on language selections.
4. Review the Data Explorer sheet - Ensure that both tables work correctly.
5. Review the Language String Explorer sheet - Ensure that you language/REGION/Variant strings were correctly brought in.
6. Review the Language Section Access sheet - Ensure that the group hierarchy is accurate for your language/REGION/Variant.
7. Export the Application and add to the .\app folder of this project.

## Final step...
Submit a PULL request and one of the project owners will review and accept/reject your pull request (with comments).
