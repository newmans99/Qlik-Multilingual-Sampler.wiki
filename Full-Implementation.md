# Description
The instructions below contain the complete implementation instructions. If you have already implemented the Basic Installation from the [README](https://github.com/newmans99/Qlik-Multilingual-Sampler) file, then skip to the [Advanced Installation](#advanced-installation) section below.

## Basic Installation
These steps will get you started quickly to explore the Multilingual Sampler application. After implementing this, you may want to consider implementing the [Advanced Installation](#advanced-installation) so that you can update/modify the strings and/or use the test users for testing user language preference settings.

### Requirements
* Qlik Sense Server (or Desktop) Sept/2017 Release or higher.
* Access to QMC, to upload helper widgets and modify connection string.

#### Steps
1. Download the [Sampler Repository ZIP file](https://github.com/newmans99/Qlik-Multilingual-Sampler/archive/master.zip)
2. Unzip the contents to a directory accessible to QMC or Desktop.
3. Import Qlik Sense application & widget from zip file using one of the methods below.

**Method 1: Qlik Sense Server -**
1. From QMC: Apps -> Import - "Your_Unzip_Path\app\Multilingual & Multi Tenant-Department Sampler.qvf"
2. From QMC: Extensions -> Import - "Your_Unzip_Path\app\LanguageHelperWidgets.zip"    

**Method 2: Qlik Sense Desktop -**
<br>NOTE: You will not be able to implement the user language preferences testing steps using Qlik Sense Desktop.
1. Copy "Your_Unzip_Path\app\Multilingual & Multi Tenant-Department Sampler.qvf" to "<user>\Documents\Qlik\Sense\Apps"
2. Unzip "Your_Unzip_Path\app\LanguageHelperWidgets.zip" to "<user>\Documents\Qlik\Sense\Extensions"
3. Restart Qlik Sense Desktop (if necessary).


## Advanced Installation
(coming soon)