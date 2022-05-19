
# Overview

The [GConnector](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4157d5d370b21014bbc5a10ce4041860.html?) for Magento 2 is an extension that allows you to easily integrate Gigya's [Customer Identity](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/414f36ba70b21014bbc5a10ce4041860.html?) with your Magento store. With the GConnector, you can easily implement such features as authentication, profile management, data analytics and third-party integrations. Increase registration rates and identify customers across devices, consolidate data into rich customer profiles, and provide better service, products and experiences by integrating data into marketing and service applications. The GConnector helps you integrate Gigya RaaS in your Magento stores quickly and easily, without compromising the unique look and different requirements and needs of each Magento store.

The connector includes the following features:

- Multi-site support (SSO)
- Field mapping
- [Data Store](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415039d070b21014bbc5a10ce4041860.html?) sync
- Back office (bi-directional) sync (configured via [field mapping](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416435cb70b21014bbc5a10ce4041860.html?))
- UID-based sync
- Session management

## Version and Compatibility
The latest version of the extension is compatible with both **Magento Enterprise Edition and Magento CE**:

- Magento versions 2.2.0 – 2.3.4
- PHP versions 7.0 – 7.2.27

# Installation

For installation instructions, see [Magento 2 - Gigya Extension Installation Guide ](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41640fd870b21014bbc5a10ce4041860.html?).

# Configuration

## Basic Configuration

The Gigya Extension for Magento 2.0 offers complete support of [Customer Identity](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/414f36ba70b21014bbc5a10ce4041860.html?) (RaaS), Gigya's end-to-end user management system. The Extension overrides the standard login and registration pages in Magento's default theme and replaces them with Gigya RaaS Screen-Sets – ready-made, embeddable UI – for login and registration.

<img src="https://dev.gigyademo.com/images/github/Magento2/The%20Gigya%20Extension%20for%20Magento%202.0%20offers.png">

> **Note:**
> 
> Before you can use RaaS in Magento 2.1, you have to configure your Gigya account. See [Setting Up RaaS in Your Gigya Account ](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416422df70b21014bbc5a10ce4041860.html?)for instructions.

The Gigya Extension replaces the **sign-in, registration, and customer account info pages** in Magento's default theme (**<Magento root>/customer/view/frontend/layout/** folder) by providing **layout XML files** that override the default layout files.

After installing, configure the basic Gigya settings in Magento:

In the Magento admin console, go to **Stores > Configuration > Gigya Identity Management > General Settings**.

<img src="https://dev.gigyademo.com/images/github/Magento2/In%20the%20Magento%20admin%20console,%20go%20to%20Stores.png">

Enter the following details:

<img src="https://dev.gigyademo.com/images/github/Magento2/Enter%20the%20following%20details.png">

Required | Field | Default | Description
-- | -- | -- | --
<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | Enabled | No | Defines if the GConnector is enabled or disabled in the current Magento instance.
<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png">  | API Key |   | The Gigya API Key for your site, as displayed in the homepage of the Gigya Console.
<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png">  | Data Center | US | Your site's data center. See Finding Your Site's Data Center.
 <img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | Encryption Key Type | Magento | Defines whether to encrypt the secret key or RSA PK without creating your own encryption key. Default uses Magento's built in encryption key.Magento is the only setting that supports using different auth keys for different sites within a multisite scenario.
<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png">  | Authentication Mode | N/A | Defines the method to which the GConnector will validate and sign all requests against the Gigya/Customer Data Cloud servers. This can be set to use either the secret assigned to the application/user key, or the Private RSA Async key. For additional information, see Signing Requests to SAP Customer Data Cloud.
<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png">  | Application Key | N/A | The Gigya Application Key you created in step 2 of the installation process.
<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png">  | Path to Your Key File |   | The full path of the file that contains the encryption key. For more information, see step 3 of the installation process.
<img src="https://dev.gigyademo.com/images/github/Magento1/unselected%20circle.png">  | Language Mode for Gigya UI | Auto | Select the language in which to present the Gigya UI in your site, or select Auto to have the language auto-selected based on your site/store language.
 <img src="https://dev.gigyademo.com/images/github/Magento1/unselected%20circle.png"> | Language Fallback | English | If you have set Language Mode for Gigya UI to Auto, select the language to be used if the page language is not supported by Gigya. For a list of the languages in which Gigya is available see Advanced Customizations and Localization.
<img src="https://dev.gigyademo.com/images/github/Magento1/unselected%20circle.png">  | Debug Mode | No | Select Yes to turn on debug mode. When set to Yes, all API calls are logged. If set to No, only errors are logged.
<img src="https://dev.gigyademo.com/images/github/Magento1/unselected%20circle.png">  | Retry Attempts | 5 | The number of retries to perform if an end-user's profile fails to save in the Magento back office. Retries are performed one minute apart, and stop when one of the attempts succeeds, or the specified number has been reached.

</div><div dir="ltr" class="resize-sensor" style="box-sizing: border-box; pointer-events: none; position: absolute; inset: 0px; overflow: hidden; z-index: -1; visibility: hidden; max-width: 100%;"><div class="resize-sensor-expand" style="box-sizing: border-box; pointer-events: none; position: absolute; inset: 0px; overflow: hidden; z-index: -1; visibility: hidden; max-width: 100%;"><div style="box-sizing: border-box; position: absolute; left: 0px; top: 0px; transition: all 0s ease 0s; width: 1089px; height: 1191px;"></div></div><div class="resize-sensor-shrink" style="box-sizing: border-box; pointer-events: none; position: absolute; inset: 0px; overflow: hidden; z-index: -1; visibility: hidden; max-width: 100%;"><div style="box-sizing: border-box; position: absolute; left: 0px; top: 0px; transition: all 0s ease 0s; width: 2158px; height: 2362.59px;"></div></div></div></div><p class="p" style="box-sizing: border-box; line-height: 1.5em; margin-top: 1.5em; margin-bottom: 1.5em;"><img class="inline" src="https://help.sap.com/doc/8b8d6fffe113457094a17701f63e3d6a/GIGYA/en-US/loio409c665a70b21014bbc5a10ce4041860_LowRes.png" style="max-width: 100%; vertical-align: middle;"></p></section></div></div></div><!--EndFragment-->
</body>
</html>Installation
For installation instructions, see [Magento 2 - Gigya Extension Installation Guide ](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41640fd870b21014bbc5a10ce4041860.html?).

Configuration
Basic Configuration
The Gigya Extension for Magento 2.0 offers complete support of [Customer Identity](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/414f36ba70b21014bbc5a10ce4041860.html?) (RaaS), Gigya's end-to-end user management system. The Extension overrides the standard login and registration pages in Magento's default theme and replaces them with Gigya RaaS Screen-Sets – ready-made, embeddable UI – for login and registration.



Note
Before you can use RaaS in Magento 2.1, you have to configure your Gigya account. See [Setting Up RaaS in Your Gigya Account ](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416422df70b21014bbc5a10ce4041860.html?)for instructions.

The Gigya Extension replaces the sign-in, registration, and customer account info pages in Magento's default theme (<Magento root>/customer/view/frontend/layout/ folder) by providing layout XML files that override the default layout files.

After installing, configure the basic Gigya settings in Magento:

In the Magento admin console, go to Stores > Configuration > Gigya Identity Management > General Settings.

Enter the following details:



Required	Field	Default	Description
	Enabled	No	Defines if the GConnector is enabled or disabled in the current Magento instance.
	API Key		
The Gigya API Key for your site, as displayed in the homepage of the Gigya Console.



	Data Center	US	Your site's data center. See Finding Your Site's Data Center.
	Encryption Key Type	Magento	
Defines whether to encrypt the secret key or RSA PK without creating your own encryption key. Default uses Magento's built in encryption key.

Magento is the only setting that supports using different auth keys for different sites within a multisite scenario.

	Authentication Mode	N/A	Defines the method to which the GConnector will validate and sign all requests against the Gigya/Customer Data Cloud servers. This can be set to use either the secret assigned to the application/user key, or the Private RSA Async key. For additional information, see [Signing Requests to SAP Customer Data Cloud](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4171989070b21014bbc5a10ce4041860.html?).
	Application Key	N/A	The Gigya Application Key you created in [step 2 of the installation process](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41640fd870b21014bbc5a10ce4041860.html?).
	Path to Your Key File		The full path of the file that contains the encryption key. For more information, see [step 3 of the installation process](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41640fd870b21014bbc5a10ce4041860.html?).
	Language Mode for Gigya UI	Auto	Select the language in which to present the Gigya UI in your site, or select Auto to have the language auto-selected based on your site/store language.
	Language Fallback	English	If you have set Language Mode for Gigya UI to Auto, select the language to be used if the page language is not supported by Gigya. For a list of the languages in which Gigya is available see [Advanced Customizations and Localization](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4141d83470b21014bbc5a10ce4041860.html?).
	Debug Mode	No	Select Yes to turn on debug mode. When set to Yes, all API calls are logged. If set to No, only errors are logged.
	Retry Attempts	5	The number of retries to perform if an end-user's profile fails to save in the Magento back office. Retries are performed one minute apart, and stop when one of the attempts succeeds, or the specified number has been reached.









































































































































































































































































































































































































































































