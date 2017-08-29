## Introduction
This sampler is designed to showcase how to build a multi-language application in Qlik Sense.

The sampler supports the most frequent ways to bring data from existing systems into Qlik. These methods include Database Tables (via Excel example DB), and Resource files (including .JSON & .RESX). 

In order to show all of these methods, when adding a new language to this sample application, please make sure to update all of the data sources so that the sampler will work for all users. Here are the instructions on how to do this. After updating the language resource files, a couple of changes to the Qlik Sense Application has to change as well.

## Before making any additions...
Make sure you are familiar with the BCP47 specification. In particular this sampler leverages the following language tags: language[-REGION[-Variant]]. Where:
* language is the primary language as specified by ISO 639, and is always two digits in lower case. 
* REGION (optional) is the language region (or dialect) specified by ISO 3166, and is always two digits in upper case.
* Variant (optional) is a variant, for support of tenant or department specific strings, which can be any string in mixed case.

For example, en (for English), en-GB (for English, Great Britain region), and en-GB-Tenant2358 (for a variant of English - British speaking Tenant #2358).

For more details on the BCP47 language-REGION-Variant specification, please see the resources at the bottom of this page.

## High Level Steps
You only need to follow the steps for the level that you are adding. For example, if you are only adding new REGIONS to an existing language, only complete the REGION section. Always complete the final step (test and pull request).
* Make sure you have completed the [Data Source Implementation](https://github.com/newmans99/Qlik-Multilingual-Sampler/wiki/Installation:-Data-Sources) steps.
* [Adding languages](./Adding-languages) (e.g., en, fr, pt, etc...)
* [Adding REGIONS](./Adding-REGIONS) (e.g., en-US, fr-CA, pt-BR, etc...)
* [Adding Variants](./Adding-Variants) (e.g., en-US-Tenant890, en-US-Finance, etc...)
* [Adding Test Users](./Adding-Test-Users)
* [Test and submit pull request](./Test-and-Submit-Pull-Request).

## Additional Resources:
* BCP47 - https://en.wikipedia.org/wiki/IETF_language_tag
* ISO 639 2 digit language Codes- https://en.wikipedia.org/wiki/ISO_639-1
* ISO 3166 2 digit REGION Codes- https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2