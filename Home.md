
# Overview - Magento 2 GConnector for Gigya Integration

The [GConnector](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4157d5d370b21014bbc5a10ce4041860.html?) for Magento 2 is an extension that allows you to easily integrate Gigya's [Customer Identity](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/414f36ba70b21014bbc5a10ce4041860.html?) with your Magento store. With the GConnector, you can easily implement such features as authentication, profile management, data analytics and third-party integrations. Increase registration rates and identify customers across devices, consolidate data into rich customer profiles, and provide better service, products and experiences by integrating data into marketing and service applications. The GConnector helps you integrate Gigya RaaS in your Magento stores quickly and easily, without compromising the unique look and different requirements and needs of each Magento store.

The connector includes the following features:

- Multi-site support (SSO)
- Field mapping
- [Data Store](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415039d070b21014bbc5a10ce4041860.html?) sync
- Back office (bi-directional) sync (configured via [field mapping](#field-mapping))
- UID-based sync
- Session management

## Version and Compatibility
The latest version of the extension is compatible with both **Magento Enterprise Edition and Magento CE**:

- Version 5.x of the plugin - up to Magento 2.3.5 and any PHP version that the relevant Magento supports
- Version 6.x of the plugin - Magneto 2.4.6 and PHP 7.4.x/8.1.x

> :memo: **Note:**
> 
> For version support that is not covered in the above (for example, M2 2.4.0 with PHP 8.0.x), please open a FR to add support in 5.x.


# Installation - Gigya Extension Installation Guide

## Installing the Gigya Extension for the First Time

> :memo: **Note:**
> 
> You need a Magento username and password to successfully complete this installation. If you do not yet have a Magento account, you can create one according to Magento documentation.
> 
> After running setup:upgrade, you may be prompted to run compilation mode. Compilation in Magento is not necessary when testing and configuring the site.

### Step 1 - Get the Extension

1. Log in via SSH and navigate to the Magento installation root.
2. Add the necessary Gigya repositories by typing the following commands
```code
composer config repositories.gigya-im git https://github.com/gigya/Magento-2
```
3. These modifications will write to Magento's root composer.json file.
4. Add the Gigya module and its dependencies:
```code
composer require gigya/magento2-im
```
5. If a particular release is required, run a command according to the following format:
```code
composer require gigya/magento2-im:5.0.0
```
6. If you experience problems with this step, make sure your root composer.json file supports non-stable versions. For example, you may need to remove the line prefer-stable:true and set minimum-stability to beta.
7. Still connected to the server using SSH, enable the module by running:
```code
bin/magento module:enable Gigya_GigyaIM
```

8. Perform a Magento upgrade using the following command:
````code
php bin/magento setup:upgrade
```

9. Don't forget to clear the Magento cache after this process as well as after carrying out any other change.
> :memo: **Note:**
> 
> These modifications will write to Magento's root composer.json file.
> 
> If you experience problems with this step, make sure your root composer.json file supports non-stable versions. For example, you may need to remove the line prefer-stable:true and set minimum-stability to beta.

10. Still connected to the server using SSH, enable the module by running:
```code
bin/magento module:enable Gigya_GigyaIM
```

11. Perform a Magento upgrade using the following command:
```code
php bin/magento setup:upgrade
```

> :memo: **Note:**
> 
> Don't forget to clear the Magento cache after this process as well as after carrying out any other change.

### Step 2 - Create a Gigya Application Key and Application Secret

To keep your Gigya data secure, your Gigya Extension will connect to Gigya using a unique Application Key, used only by this extension.

See [instructions for creating an Application Key](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/2da86a02352940de9e0946bc7f1b4e53/6d7bed554d8b4cf09a16faadd5519d1b.html).

Along with the Application Key, you will be assigned an Application Secret as a password.

### Step 3 - Encrypt Your Application Secret

#### Generate a Key

Generate any random 32-character hexadecimal key. Any method to do so can be used.
For example:
```code
date | md5sum
```

Save the generated key inside Magento's "var" directory, e.g. "var/enc.key".

#### Encrypt the Secret

Use the generated key to encrypt your application secret. In Magento's root directory, run the following commands:
```code
php vendor/gigya/magento2-im/Helper/CmsStarterKit/cli/encryption.php -e "(your_user_secret_key)" `cat var/enc.key`
```
Save the resulting string in the database by running the following SQL query:
```code
insert into gigya_settings values(1, 'previously_generated_string', 1);
```

### Disabling the Gigya Extension

To disable the Gigya extension, run the following command:
```code
php bin/magento module:disable Gigya_GigyaIM --clear-static-content
```

# Configuration

## Basic Configuration

The Gigya Extension for Magento 2.0 offers complete support of [Customer Identity](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/414f36ba70b21014bbc5a10ce4041860.html?) (RaaS), Gigya's end-to-end user management system. The Extension overrides the standard login and registration pages in Magento's default theme and replaces them with Gigya RaaS Screen-Sets – ready-made, embeddable UI – for login and registration.

<img src="https://dev.gigyademo.com/images/github/Magento2/The%20Gigya%20Extension%20for%20Magento%202.0%20offers.png">

> :memo: **Note:**
> 
> Before you can use RaaS in Magento 2.1, you have to configure your Gigya account. See [Setting Up RaaS in Your Gigya Account ](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/416422df70b21014bbc5a10ce4041860.html?)for instructions.

The Gigya Extension replaces the **sign-in, registration, and customer account info pages** in Magento's default theme (**<Magento root>/customer/view/frontend/layout/** folder) by providing **layout XML files** that override the default layout files.

After installing, configure the basic Gigya settings in Magento:

In the Magento admin console, go to **Stores > Configuration > Gigya Identity Management > General Settings**.

<img src="https://dev.gigyademo.com/images/github/Magento2/In%20the%20Magento%20admin%20console,%20go%20to%20Stores.png">

Enter the following details:

> <img src="https://dev.gigyademo.com/images/github/Magento2/Enter%20the%20following%20details.png">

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

> <img src="https://dev.gigyademo.com/images/github/Magento2/Click%20Save%20Config..png">

# Configure Display of Configured Screen-Sets

Navigate to **Content -> Widgets -> Add Widget -> Continue -> Widget Options** to configure the Display Widgets.

You can select either **Embed** or **Popup** as the Display Type:

> <img src="https://dev.gigyademo.com/images/github/Magento2/You%20can%20select%20either%20Embed%20or%20Popup.png">

> <img src="https://dev.gigyademo.com/images/github/Magento2/You%20can%20select%20either%20Embed%20or%20Popup%20-%20second%20image.png">

# Configure Screens Using Code

## Gigya Registration and Login

The connector implements RaaS registration by providing a new **customer_account_create.xml** layout file that replaces Magento's default "Create an Account" page.

<img src="https://dev.gigyademo.com/images/github/Magento2/See%20the%20relevant%20code%20in%20the%20Extension.png"> See the relevant code in the Extension:

| | Code| 
|---- | ---- | 
|File |**<Gigya Extension root>/view/frontend/layout/customer_account_create.xml**|
|Code Snippet | `<referenceContainer name="content"><!-- remove original registration form --><referenceBlock name="customer_form_register" remove="true" /><block class="Gigya\GigyaIM\Block\Form\GigyaRegister" name="gigya_customer_form_register"template="Gigya_GigyaIM::gigya_register.phtml"><container name="form.additional.info" as="form_additional_info"/><container name="customer.form.register.fields.before" as="form_fields_before" label="Form Fields Before"htmlTag="div" htmlClass="customer-form-before"/</block></referenceContainer>`|
|Description | First, the layout file references Magento's original customer_form_register block and removes it.<br />Then a new block is defined using:<br />- The PHP code from **<Gigya Extension root>/Block/Form/GigyaRegister.php**<br />- The script from **<Gigya Extension root>/view/frontend/templates/gigya_register.phtml.**<br />The other RaaS functions are implemented in a similar way.|

The connector implements RaaS Login by providing a new **customer_account_login.xml** layout file that replaces Magento's default "Sign In" page.

<img src="https://dev.gigyademo.com/images/github/Magento2/See%20the%20relevant%20code%20in%20the%20Extension.png"> See the relevant code in the Extension:

| | Code| 
|---- | ---- | 
|File |**<Gigya Extension root>/view/frontend/layout/customer_account_login.xml**|
| Code Snippet |`<referenceContainer name="content"> <referenceContainer name="customer.login.container" remove="true" /> <block class="Gigya\GigyaIM\Block\Form\GigyaLogin" name="gigya_customer_form_login" template="Gigya_GigyaIM::gigya_login.phtml"> </block> </referenceContainer>`|
| Description |First, the layout file references Magento's original customer.login.container container and removes it.<br />Then a new block is defined using:<br />- The PHP code from **<Gigya Extension root>/Block/Form/GigyaLogin.php** <br />- The script from **<Gigya Extension root>/view/frontend/templates/gigya_login.phtml.** |

# Gigya Update Profile

The connector implements RaaS Edit Profile by providing a new customer_account_index.xml layout file that replaces Magento's default "Account Info" page.

<img src="https://dev.gigyademo.com/images/github/Magento2/See%20the%20relevant%20code%20in%20the%20Extension.png"> See the relevant code in the Extension:

| | Code| 
|---- | ---- | 
|File |**<Gigya Extension root>/view/frontend/layout/customer_account_index.xml**|
|Code Snippet  | `<update handle="customer_account"/><body><referenceContainer name="content"><block class="Gigya\GigyaIM\Block\Account\Dashboard\GigyaInfo" name="gigya_customer_account_dashboard_info" as="gigya_info" template="Gigya_GigyaIM::account/dashboard/gigya_info.phtml" cacheable="false"/></referenceContainer></body>`|
|Description |A new block is defined using:<br />- The PHP code from **<Gigya Extension root>/Block/Account/Dashboard/GigyaInfo.php**<br />- The script from **<Gigya Extension root>/view/frontend/templates/account/dashboard/gigya_info.phtml.** |

# How to Add RaaS Screen-Sets to Other Pages/Themes

To implement RaaS screen-sets in other pages or in your own custom theme files, invoke the RaaS blocks as defined in the Gigya Extension's XML files above.

For example, to implement the Gigya Login screen-set in a custom layout file, add the following code:

        <block class="Gigya\GigyaIM\Block\Form\GigyaLogin" 
        name="gigya_customer_form_login" template="Gigya_GigyaIM::gigya_login.phtml"> 
        </block>

# How to Customize the Screen-Set Options

By default, the GConnector calls Gigya's default screen-sets and passes minimal parameters:

<img src="https://dev.gigyademo.com/images/github/Magento2/See%20the%20relevant%20code%20in%20the%20Extension.png"> See the relevant code in the Extension:

| | Code| 
|-- | -- | 
|File |In **<Gigya Extension root>/view/frontend/templates/ - gigya_login.phtml or gigya_register.phtml**|
|Method |**screenSetParams**|
Code Snippet  | `var screenSetParams = {screenSet: "Default-RegistrationLogin",containerID: "gigya-login",startScreen: "gigya-login-screen",mobileScreenSet: "" // optional - for using separate mobile screen-set.};`|

To configure screen-set parameters:

1. Copy the relevant template file **(gigya_login.phtml**, **gigya_register.phtml**, or **gigya_info.phtml**) to the respective templates folder in your own theme.

2. Edit your copy of the template file to change/add values in the **screenSetParams** object as needed.

    For example:
    - Change **screenSet** if you have created or renamed a screen-set when setting up RaaS in Gigya.
    - Set **containerID** to the ID of a <div> element on the page in which you want the login or registration form to appear.

        var screenSetParams = {
        screenSet: "custom-RegistrationLogin",
        containerID: "myDiv",
        startScreen: "gigya-login-screen",
        };

    > :memo: **Note**
    > 
    > For full information about possible parameters and permitted values, see the [accounts.showScreenSet](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/413a5b7170b21014bbc5a10ce4041860.html?) documentation.

3. In the file in which you invoke the screen-set block (see How to Add RaaS Screen-Sets to Other Pages/Themes), make sure to point to your theme's copy of the template file (template=**"<your theme path>**::gigya_login.phtml").

    For example, if you copied and modified the gigya_login.phtml file into a theme called "MyTheme", invoke the screen-set as follows:

        <block class="Gigya\GigyaIM\Block\Form\GigyaLogin" 
        name="gigya_customer_form_login" template="MyTheme::gigya_login.phtml"> 
        </block>

## Using Gigya Screens for Guest Checkout

If [guest checkout is disabled in the Magento admin](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fdocs.magento.com%2Fm2%2Fee%2Fuser_guide%2Fsales%2Fcheckout-guest.html), when a user clicks **Proceed to Checkout**, Gigya's login/registration screen will pop up.

## Field Mapping

## Default Mapping

The GConnector references a default JSON file that maps the data of the following fields from Gigya to Magento:

- UID
- Email
- First name
- Last name
- Gender
- Date of birth

# Create a Custom Mapping

You can create your own JSON files that includes field mapping definitions that suit your needs. Referencing this file will override all default field mappings, except for Gigya's UID, the mapping of which is built in to the module. Therefore, we recommend that you use the existing JSON file as a baseline for your custom mapping, and customize as necessary. The field mapping file can be saved anywhere on the server, providing that the Unix user running the server (usually "www-data") has read access to it.

Each field mapping definition is a single JSON object, and includes the following parameters:

|Parameter Name | Description|
|---- | -----|
|cmsName | Name of Magento field (case sensitive). When mapping a Gigya user field to a Magento custom field, you need to indicate that this is a custom field, by adding the prefix "custom_" to the cmsName, e.g. "custom_vipCustomer".|
|cmsType | The field data type in Magento - int (short/long), string (varchar(X)), date, Boolean, text.|
|gigyaName | Name of Gigya field (case sensitive).|
|gigyaType | The field data type in Gigya.|
|direction | The direction of the field mapping. Supported values:<br />- g2cms - syncs values from Gigya into Magento's database. Any modification performed on Magento's side can be overwritten by the data in Gigya.<br />- cms2g - syncs values from Magneto into Gigya's database. Any modification performed on Gigya's side can be overwritten by the data in Magento.<br />- both - bi-directional sync<br />:memo:**Note:** When using Offline Sync, the only supported direction is g2cms. If **both** is defined, then it will sync **only** from CDC to the CMS, and if cms2g is defined, the entire entry will be ignored.|

**Example**: The following file maps the **profile.nickname** field from Gigya to the **prefix** field in Magento and the **data.middle_name** field from Gigya to the **middlename** field in Magento:

        [ 
          {
            "cmsName": "prefix",
            "cmsType": "text",
            "gigyaName": "profile.nickname",
            "gigyaType": "string",
            "direction": "both"
          },
          {
            "cmsName": "middlename",
            "cmsType": "text",
            "gigyaName": "data.middle_name",
            "gigyaType": "string",
            "direction": "both"
          }
        ]

# Reference the JSON File

Once your file is saved, reference it in the field mapping module.

1. In Magento, navigate to **Stores > Configuration > Gigya Identity Management > Field Mapping**.
2. Specify the full path and file name of the field mapping JSON file.
3. Click **Save Config**.

## Offline Sync

To enable syncing of a user's data within the CMS to data stored in CDC, enable Offline Sync and configure it accordingly. This may be especially useful for maintaining Consent statements in real-time between CDC and the CMS data.

## Use Hook to Transform Data

In some cases, you may want to map fields between Gigya and Magento that have different types, or that have different logic. For example, gender in Magento is an integer, with 3 possible values: "1" for male, "2" for female, "3" for undefined. The corresponding Gigya gender field is a string, that accepts "m", "f" and "u". An example of a field having the same type but different logic is date of birth: at Gigya, this is comprised of 3 separate fields, one each for day, month and year. At Magento, this is one field.

The GConnector includes two hooks that can be used to transform the data in these cases.

**Hook: gigya_pre_field_mapping**

Fired upon synchronization from Gigya to Magento.

Parameters:

- **gigya_user** - the Gigya user object.

- **customer** - an empty Magento user object.

**Hook: pre_sync_to_gigya**

Fired upon synchronization from Magento to Gigya.

Parameters:

- **customer** - the Magento user object.

- **gigya_user** - an empty Gigya user object.

The following is an example of how to add custom data transformation hooks.

Default **CMS Sync** Field Mapping
     
        <?php
        /**
         *
         */ 

        namespace Gigya\GigyaIM\Observer;

        use Gigya\GigyaIM\Helper\CmsStarterKit\user\GigyaUser;
        use Gigya\GigyaIM\Helper\CmsStarterKit\user\GigyaProfile;
        use Magento\Framework\Event\ObserverInterface;  
        use Magento\Customer\Model\Data\Customer;
        use Magento\Framework\Event\Observer;
        
        /**
         * DefaultCMSSyncFieldMapping
         *
         * Default g2cms field mapping implementation. For now only attributes gender and date of birth (dob)
         *
         * To be effective one have to declare this observer on event 'gigya_pre_field_mapping'.
         */
        class DefaultCMSSyncFieldMapping implements ObserverInterface
         {
             /**
             * Method execute
             *
             * @param Observer $observer
             */
            public function execute(Observer $observer)
            {
                 /** @var GigyaUser $gigyaUser */
                $gigyaUser = $observer->getData('gigya_user');
 
                /** @var GigyaProfile $gigyaProfile */
                  $gigyaProfile = $gigyaUser->getProfile();
                /** @var Customer $magentoCustomer */
                $magentoCustomer = $observer->getData('customer');
 
                // 'Translate' the gender code from Gigya to Magento value
                switch ($gigyaProfile->getGender()) {
                    case 'm':
                        $magentoCustomer->setGender('1');
                        break;
 
                    case 'f':
                        $magentoCustomer->setGender('2');
                        break;
 
                    default:
                        $magentoCustomer->setGender('3');
                }
        
                // 'Translate' the date of birth code from Gigya to Magento value
                $birthDay = $gigyaProfile->getBirthDay();
                $birthMonth = $gigyaProfile->getBirthMonth();
                $birthYear = $gigyaProfile->getBirthYear();
                if ($birthDay && $birthMonth && $birthYear) {
                    $magentoCustomer->setDob(
                         sprintf(
                            '%s-%s-%s',
                            $birthYear,
                            str_pad($birthMonth, 2, '0', STR_PAD_LEFT),
                             str_pad($birthDay, 2, '0', STR_PAD_LEFT)
                        )
                    );
                }
        
                // 'Translate' the subscribe boolean code from Gigya to Magento value
                $customerData = $gigyaUser->getData('subscribe');
                  if (isset($customerData['subscribe'])) {
                      if ($customerData['subscribe'] === 'false') {
                        $gigyaUser->setData(array_merge($customerData, ['subscribe' => 0, 'data' => ['subscribe' => 0]]));
                    }
                    if ($customerData['subscribe'] === 'true') {
                        $gigyaUser->setData(array_merge($customerData, ['subscribe' => 1, 'data' => ['subscribe' => 1]]));
                    }
                } 

        // Test kids
        $gigyaData = $gigyaUser->getData();
        if (array_key_exists('kids', $gigyaData)) {
            $kidValue = $gigyaData['kids'];
            if ($kidValue === 'Kid1') {
                $magentoCustomer->setData('gigya_first_kid', 'Hello!');
            }
        } 
        
                // Test subscription
                $subscription = $gigyaUser->getSubscriptionById('june11th_01');
                if ($subscription) {
                    $food = array('hpouhf');
                    $magentoCustomer->setData('gigya_pets_nickname', json_encode($food));
                }
            }
        }

Default **Gigya Sync** Field Mapping

        <?php
        /**
         *
         */
         
        namespace Gigya\GigyaIM\Observer;
         
        use Gigya\GigyaIM\Helper\CmsStarterKituser\GigyaSubscription;
        use Gigya\GigyaIM\Helper\CmsStarterKituser\GigyaSubscriptionContainer;
        use Gigya\GigyaIM\Helper\CmsStarterKituser\GigyaUser;
        use Gigya\GigyaIM\Helper\CmsStarterKituser\GigyaProfile;
        use Magento\Customer\Model\Data\Customer;
        use Magento\Framework\Event\ObserverInterface;
        use Magento\Framework\Event\Observer;
 
        /**
         * DefaultCMSSyncFieldMapping
         *
         * Default cms2g field mapping implementation. For now only attributes gender and date of birth (BirthDay BirthMonth BirthYear)
         *
         * To be effective one have to declare this observer on event 'pre_sync_to_gigya'.
         *
         */
        class DefaultGigyaSyncFieldMapping implements ObserverInterface
        {
            /**
             * Method execute
             *
             * @param Observer $observer
             */
            public function execute(Observer $observer)
            {
                /** @var GigyaUser $gigyaUser */
                $gigyaUser = $observer->getData('gigya_user');
 
                /** @var Customer $magentoCustomer */
                $magentoCustomer = $observer->getData('customer');
                /** @var GigyaProfile $gigyaProfile */
                $gigyaProfile = $gigyaUser->getProfile();
 
                // 'Translate' the gender code from Magento to Gigya value
                switch($magentoCustomer->getGender()) {
                    case 1:
                        $gigyaProfile->setGender('m');
                        break;
 
                    case 2:
                        $gigyaProfile->setGender('f');
                        break;
 
                    default:
                        $gigyaProfile->setGender('u');
                }
 
                // 'Translate' the date of birth code from Gigya to Magento value
                $dob = $magentoCustomer->getDob();
 
                if ($dob !== null && trim($dob) !== '') {
                    $date = new \Zend_Date($dob, 'YYYY-MM-dd');
                    $birthYear = (int)$date->get(\Zend_Date::YEAR);
                    $birthMonth = (int)$date->get(\Zend_Date::MONTH);
                    $birthDay = (int)$date->get(\Zend_Date::DAY);
 
                    $gigyaProfile->setBirthDay($birthDay);
                    $gigyaProfile->setBirthMonth($birthMonth);
                    $gigyaProfile->setBirthYear($birthYear);
                }
 
                // Test kids
                $kidValue = $magentoCustomer->getCustomAttribute('gigya_first_kid')->getValue();
                if ($kidValue === 'Kid1') {
                    $gigyaUser->setData(array('kids' => 'Kid2'));
                }
 
                // Test subscription
                $subscription = new GigyaSubscription(null);
                $subscription->setTags('["dsofuhdspu","dsfhdf","gqsfdqsf","qdfdsfdqsf"]');
                $gigyaUser->addSubscription('june11th_01', $subscription);
            }
        }

# Session Management

## Session Synchronization between the Platforms

When the GConnector is configured, the Magento user session mirrors the Gigya user session:

- When a user logs into Gigya in your site, they are also logged into Magento.
- When a user logs out from Gigya, they are also logged out from Magento.

## Session Expiration

To configure the length of the users' session:
1. Go to **Stores > Configuration > Gigya Identity Management** and select **Session Management**.
2. In the Session Management configuration window, under **Mode**, choose between a fixed or extended mode.
    - Fixed: The duration of the session equals to the defined session duration. Once that time has passed, the user is logged out.
    - Extended: The session is restarted when the user performs actions that entail calls to the server.
3. Specify the **Session Duration**.
4. Save configurations.

> :memo: **Note:**
> 
> Gigya recommends using dynamic sessions whenever inside an SSO group. For additional information, see [Managing Session Expiration](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4164ae5a70b21014bbc5a10ce4041860.html?).
> 
> To enable single-logout for a site group, see [GConnector Single Logout In SSO Groups](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4157e8c970b21014bbc5a10ce4041860.html?).

# UID-Based Sync

Data sync between Gigya and Magento is based on Gigya's UID. This way, user information is independent of any input provided by the user (such as name or email), and passed consistently between systems, so as to provide a seamless integration and improve the users' experience. The UID field is created automatically in Magento when installing the GConnector. When configuring Gigya for CMS integrations, the email is always the login identifier (included in the **loginID**).

In Magento, the users' email serves as their identifier. Therefore, the email field in Magento is mapped to the emails stored in Gigya's **loginID**. This cannot be overridden by field mapping.

The login/registration flows in this case require that at least one email that is recognized in Gigya as a login identifier is unique to the user. After a user logs in or registers, the flow is as follows:

1. Following Gigya's **onLogin** event, the UID is passed.

2. The GConnector checks if the UID exists in the Magento database:

    - Login: If the UID exists in the database, the system makes sure that at least one of the emails in the **loginID** is unique to this user, logs the user in and sets that email address in Magento. If **all** of the user's **loginID** emails are saved to other users (other UIDs), the user will not be logged in, and will receive an error.
    - Register: If the UID does not exist, the system makes sure that at least one of the emails in the loginID is unique to this user, registers a new user and sets that email address in Magento. If **all** of the user's **loginID** emails are saved to other users (other UIDs), the user will not be logged in, and will receive an error.

> :memo: **Note:**
> 
> You can check to see whether users have a UID, or write a Gigya UID for users if it's missing in Magento. This information is stored in the customer_entity_varchar table. The UID is saved as a value linked to an attribute (#135), with the code gigya_uid.

# Multi-Site Support

The GConnector for Magento 2 supports multi-site installations, and single sign-on (SSO). On Magento, you should configure each site separately. Defining the sites as a group is done on Gigya. For more information, see [Site Groups and Single Sign-On](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4171e65270b21014bbc5a10ce4041860.html?).

When configuring an SSO segment, the session management of all sites in the segment should share the same definition:

- Fixed: when all sites in the segment are set to fixed session management, the start of the session is counted from the first site to which the user logged in.
- Dynamic: when all sites in the segment are set to dynamic session management, the session is restarted with every call to the server. The best practice is to set the session duration to the same length for all sites that share an SSO segment.

# Disable The Gconnector for a Site in a Group

You can disable the Gigya GConnector on specific sites of a group by entering the **Gigya Identity Management > General Settings** tab for the site and changing the **Enabled** field to **No**.

<img src="https://dev.gigyademo.com/images/github/Magento2/You%20can%20disable%20the%20Gigya%20GConnector%20on.png">

# Logs

The Gigya Extension's logs can be found inside the Magento system logs.

- In **regular mode** (when Magento's debug mode is off), the Extension only logs its error messages, in the following structure:
        
        Date: <DATE>,kibana call id:<CALL ID>, API call: <API CALL>,Error: <GIGYA'S NATIVE ERROR MESSAGE>

- In **debug mode** (when Magento's debug mode is activated), the Extension logs every call to the Gigya API as follows:
    
    - Request: The API call
    - Response: The native response message/object

# Single Sign-On (SSO)

The Extension supports Single Sign-On (SSO), meaning that you can define two or more of your Magento stores as a site group with shared login sessions. For more information and instructions, see [Site Groups and Single Sign-On](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4171e65270b21014bbc5a10ce4041860.html?) in the Gigya documentation.

# User Deletion

This module supports user deletion. To enable user deletion, you must first [configure an AWS bucket](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417d97b570b21014bbc5a10ce4041860.html?).

You can remove users in one of two ways:

- Full delete

- Tag deleted user

Choosing **Full delete** is not recommended, as it runs completely automatically and deleted users can never be recovered. This means that if you accidentally delete a user that has an active invoice, there will be no way to recover the user's information.

It is recommended to choose the **Tag deleted user** option. This will add a flag to the user that you can then run a cron job on, so you can ensure that there are no outstanding business-related issues that require the user's data, and then you can delete the user.

To enable user deletion:

1. Go to the **User Deletion** tab of the **Gigya Identity Management** module.
1. Set the **Enabled** field to **Yes**.
1. Set **Deletion Type** to **Tag deleted user**.
1. Set the **Job Frequency** you prefer.
1. Enter an **Email on Success** email address; this is required and must be a valid email address.
1. Optionally, add an **Email on Failure** email address.
1. Finally, add the details to your [AWS bucket](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/417d97b570b21014bbc5a10ce4041860.html?) where the CSV file from Gigya IDX is stored.

    You can also find a deletion log in magento/var/log.

<img src="https://dev.gigyademo.com/images/github/Magento2/You%20can%20also%20find%20a%20deletion%20log.png">

# Troubleshooting

## General

- The server clock must be set to GMT+0, otherwise errors and unexpected behaviors may occur. We recommend using NTP daemon to ensure that the server time is accurate.

- Gigya screen-sets must entirely replace any login, registration, etc., screen provided by the CMS. The CMS registration, login and edit profile screens should not be rendered at all. Otherwise, the Gigya screen is placed inside the CMS screen and both will behave unexpectedly.

- After changing the value of the application key, you must re-enter the application secret.

## Magento-Related Troubleshooting

You can test to see whether the module is installed correctly by logging into a site where the GConnector is installed using Gigya screens, then opening the browser's developer tools and typing gigyaCMS.authenticated. If you have logged in successfully, this should return "true".

|Issue | Possible Solution|
|-- | --|
|When loading the site, a "Service Temporarily Unavailable" message is displayed. | Sometimes Magento fails to delete the .maintenance flag after performing maintenance tasks.To delete it:Navigate to the var folder under site rootCheck if the .maintenance.flag file exists (e.g. by typing ls -a)If it exists, delete it and reload the site.|
|Magento doesn't load correctly after changes have been made. | To clear all cache or generated files, clean the following folders, except for .htaccess files:pub/staticvar/cachevar/generation|
|When trying to log into the admin console the following message is displayed: "You did not sign in correctly or your account is temporarily disabled". | Run the following command from the Magento root folder:`php bin/magento admin:user:unlock <username>`|

- After installation be sure that you have run:
    - php bin/magento setup:upgrade
- Then clear the cache using both:
    - php bin/magento cache:clean
    - php bin/magento cache:flush