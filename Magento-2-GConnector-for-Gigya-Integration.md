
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

<img src="https://dev.gigyademo.com/images/github/Magento2/The%20number%20of%20retries%20to%20perform%20if.png">

##  Roles and Permissions: Best Practice

The Gigya extension creates a new permission in Magento: **Edit Gigya General Settings**. Only users with this permission can configure the Gigya settings page.

We recommend that after you install the extension as described above, you do the following:

- Go to **System > Permissions > User Roles > New Role** and create a role called **Gigya Major Admin**.

- Go to **Role Resources** and add the permission **Edit Gigya General Settings** to the new role.

## RaaS Screen-Sets

You can configure Gigya's screen-sets for Magento in the Magento admin console, or by adding code.

$# Configuring Screens in the Magento Admin Console

1. In the Magento admin console, go to **Stores > Configuration > Gigya Identity Management > Screen-Sets**.
2. Under **Login/Registration Screen-set**:
    a. Under **Desktop screen-set ID**, specify the name of the Gigya screen-set to use for login and registration. If you want it to be different from the default, remove the checkmark from **Use system value**, then specify the name.
    b. If you are using a different screen-set for mobile screens, specify that under **Mobile Screen-set ID**.
3. Repeat for the screens you wish to use in the **Profile Update** screen-set.
4. Repeat for any custom screen-sets you are using, e.g., Default-LiteRegistration.
    a. Select the **Sync Data** option if you want any data entered by the user synced to Magento when the form successfully completes. Synchronization is done in accordance with the configured [field mapping schema](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416435cb70b21014bbc5a10ce4041860.html?).
5. Click **Save Config**.

<img src="https://dev.gigyademo.com/images/github/Magento2/Click%20Save%20Config..png">

# Configure Display of Configured Screen-Sets

Navigate to **Content -> Widgets -> Add Widget -> Continue -> Widget Options** to configure the Display Widgets.

You can select either **Embed** or **Popup** as the Display Type.

<img src="https://dev.gigyademo.com/images/github/Magento2/You%20can%20select%20either%20Embed%20or%20Popup.png">

<img src="https://dev.gigyademo.com/images/github/Magento2/[You%20can%20select%20either%20Embed%20or%20Popup](https://dev.gigyademo.com/images/github/Magento2/You%20can%20select%20either%20Embed%20or%20Popup%20-%20second%20image.png).png">

# Configure Screens Using Code

## Gigya Registration and Login

The connector implements RaaS registration by providing a new **customer_account_create.xml** layout file that replaces Magento's default "Create an Account" page.

<img src="https://dev.gigyademo.com/images/github/Magento2/See%20the%20relevant%20code%20in%20the%20Extension.png"> See the relevant code in the Extension:

 | Code| 
-- | -- | 
File |`<Gigya Extension root>/view/frontend/layout/customer_account_create.xml`
Code Snippet  | `<referenceContainer name="content">
    <!-- remove original registration form -->
    <referenceBlock name="customer_form_register" remove="true" />
  
    <block class="Gigya\GigyaIM\Block\Form\GigyaRegister" name="gigya_customer_form_register"
        template="Gigya_GigyaIM::gigya_register.phtml">
        <container name="form.additional.info" as="form_additional_info"/>
        <container name="customer.form.register.fields.before" as="form_fields_before" label="Form Fields Before"
            htmlTag="div" htmlClass="customer-form-before"/>
    </block>
</referenceContainer>`
Description | First, the layout file references Magento's original customer_form_register block and removes it.<br />Then a new block is defined using:<br />The PHP code from <Gigya Extension root>/Block/Form/GigyaRegister.php<br />The script from <Gigya Extension root>/view/frontend/templates/gigya_register.phtml.<br />The other RaaS functions are implemented in a similar way.

The connector implements RaaS Login by providing a new customer_account_login.xml layout file that replaces Magento's default "Sign In" page.

<img src="https://dev.gigyademo.com/images/github/Magento2/See%20the%20relevant%20code%20in%20the%20Extension.png"> See the relevant code in the Extension:

 | Code| 
-- | -- | 
File |`<Gigya Extension root>/view/frontend/layout/customer_account_create.xml`
Code Snippet  | `<referenceContainer name="content">
    <!-- remove original registration form -->






























































































































































































































































































































































































































































