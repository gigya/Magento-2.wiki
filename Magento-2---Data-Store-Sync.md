# Overview

If you are using Gigya's [Data Store](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415039d070b21014bbc5a10ce4041860.html?) (DS), synchronization between Magento and the Data Store is available through an optional, separate module that can be installed on top of the main Gigya Extension for Magento.

The DS Sync module pulls data from Gigya's Data Store and maps it into the user account database in Magento.

Customers who only use Gigya's account storage, and do not use the Gigya Data Store service, do not have to install this additional module.

# Installation and Implementation

To implement DC sync, follow these steps:

1.Download and save DS Sync | <img src="https://dev.gigyademo.com/images/github/Magento2/arrow%20in%20diagram.png"> | 2.Map fields | <img src="https://dev.gigyademo.com/images/github/Magento2/arrow%20in%20diagram.png"> | 3.Select Method | <img src="https://dev.gigyademo.com/images/github/Magento2/arrow%20in%20diagram.png"> | 4.Enable Module | 
---- | ---- | ---- | --- | ---- | --- | ---- | 

# 1. Download and Save DS Sync

1. Download the DS module for Magento 2.1 [here](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fdevelopers.gigya.com%2Fdownload%2Fattachments%2F38865176%2FMagento-2-DS-master.zip%253fversion%3D1%26modificationDate%3D1508321166000%26api%3Dv2).

2. In the Magento root folder, create the following folder structure (the "app" directory should already exist): app/code/Gigya/GigyaDS.

3. Unzip the module into this directory.

# 2. Map Fields

Map the fields whose data you wish to sync between the Data Store and Magento. This mapping will apply on the front-end, in the following scenarios:

- New user registers

- Existing user logs in

- User edits their profile

Each field mapping definition is a single JSON object, and includes the following parameters:

Required | Key | Description |
| ---- | ---- | ---- |
|<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **cmsName** | Name of the field in Magento (case sensitive). If you are mapping custom EAV attributes (e.g. attributes added by installing additional modules), these attributes must be prefixed by "custom_". For example: `"cmsName": "custom_pet_name"`
|<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **cmsType** | The field data type in Magento - int (short/long), string (varchar(X)), date, Boolean.
|<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **gigyaName** | Field in Gigya DS in the following format: **ds**.<type>.<fieldname> , where ds is fixed, and the type (table) and field name should be specified (case sensitive). |
|<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **gigyaType** | The field data type in Gigya (e.g., string).
|<img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **custom** | An array in which to specify the Data Store **oid** parameter.

**Example:** The following file maps the **ds.test.data** field from Gigya DS to a field called **custom2** in Magento:

        [
            {
                "cmsName": "custom_pet_nickname",
                "cmsType": "string",
                "gigyaName": "ds.pets.nickname",
                "gigyaType": "string",
                "custom": {
                    "old": "gigya_pets"
                }
            },
            {
                "cmsName": "custom_pet_animaltype",
                "cmsType": "string",
                "gigyaName": "ds.pets.animalType",
                "gigyaType": "string",
                "custom": {
                    "old": "gigya_pets"
                }
            }
        ]

## Reference the JSON File

Once your file is saved, reference it in the Data Store module.

1. In Magento, navigate to **Stores > Configuration > Gigya Identity Management > Data Store**.

2. Specify the full path and file name of the DS field mapping JSON file.

3. Click **Save Config**.

## Use Hook to Transform DS Data

In some cases, you may want to map fields between Gigya and Magento that have different types, or that have different logic. For example, a field that is an integer in Magento, while the corresponding Gigya field is a string. In these cases, the module provides you with a hook for data transformation.

**Hook: gigya_client_gigya_ds_data_alter**

Fired on Magento to Gigya synchronization

Parameters:

- "gigya_user" : the Gigya user object

- "customer" : an empty Magento Customer model

# 3. Select Method

In Magento, navigate to **Stores > Configuration > Gigya Identity Management > Data Store** to define the data extraction method, whether [Get](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4151948570b21014bbc5a10ce4041860.html?) or [Search](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415206b370b21014bbc5a10ce4041860.html?).

- When passing a single OID, use get.

- When using multiple OIDs, use search.

# 4. Enable the Module

On the server, run the following command:

        bin/magento module:enable Gigya_GigyaDS
