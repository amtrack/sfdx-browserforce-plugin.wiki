> [!NOTE]
>
> Fortunately Salesforce has closed some gaps in the Metadata API. 🎉
> 
> Where previously browser automation was needed,
> you can now apply the setting using your Scratch Org Definition File or a deployment. ✅

## Communities

- 🔗 Salesforce Setup Menu: Feature Settings > Digital Experiences > Settings `/lightning/setup/NetworkSettings/home`
- 👉 Checkbox "Enable Digital Experiences"
- 🚀 implemented in [sfdx-browserforce-plugin@1.2.0](https://github.com/amtrack/sfdx-browserforce-plugin/releases/tag/v1.2.0) March 2019
- ✅ supported in Metadata [CommunitiesSettings](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_communitiessettings.htm) `enableNetworksEnabled` since Salesforce API v47.0 (Winter '20)
- ❌ removed in [sfdx-browserforce-plugin@5.0.0](https://github.com/amtrack/sfdx-browserforce-plugin/releases/tag/v5.0.0) July 2025

<img width="809" alt="Screenshot Communities" src="https://github.com/user-attachments/assets/c6a8a447-b470-430b-b391-2833b9dd45f3" />

Deprecated `browserforce-config.json`:

```json
{
  "$schema": "https://github.com/amtrack/sfdx-browserforce-plugin/blob/v4.8.2/src/plugins/schema.json",
  "settings": {
    "communities": {
      "enabled": true
    }
  }
}
```

For Scratch Orgs, please use a `config/project-scratch-def.json` like this:

```json
{
  "orgName": "Browserforce",
  "edition": "Developer",
  "language": "en_US",
  "features": ["Communities"],
  "settings": {
    "communitiesSettings": {
      "enableNetworksEnabled": true
    }
  }
}
```

For Sandbox and Production orgs, enable the setting using an explicit deployment:

```shell
sf project deploy start --source-dir sfdx-source/settings/Communities.settings-meta.xml
```

`sfdx-source/settings/Communities.settings-meta.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<CommunitiesSettings xmlns="http://soap.sforce.com/2006/04/metadata">
    <enableNetworksEnabled>true</enableNetworksEnabled>
</CommunitiesSettings>
```

## LoginAccessPolicies

administratorsCanLogInAsAnyUser

- 🔗 Salesforce Setup Menu: Security > Login Access Policies (`/partnerbt/loginAccessPolicies.apexp`)
- 👉 Checkbox "Administrators Can Log in as Any User"
- 🚀 implemented in [sfdx-browserforce-plugin@0.3.0](https://github.com/amtrack/sfdx-browserforce-plugin/releases/tag/v0.3.0) February 2018
- ✅ supported in Metadata [SecuritySettings](hhttps://developer.salesforce.com/docs/atlas.en-us.222.0.api_meta.meta/api_meta/meta_securitysettings.htm) `enableAdminLoginAsAnyUser` since Salesforce API v47.0 (Winter '20)
- ❌ removed in [sfdx-browserforce-plugin@5.0.0](https://github.com/amtrack/sfdx-browserforce-plugin/releases/tag/v5.0.0) July 2025

<img width="561" alt="Screenshot Administrators Can Log in as Any User" src="https://github.com/user-attachments/assets/de267548-3075-4b88-9a45-8662c442fd1e" />

Deprecated `browserforce-config.json`:

```json
{
  "$schema": "https://github.com/amtrack/sfdx-browserforce-plugin/blob/v4.8.2/src/plugins/schema.json",
  "settings": {
    "security": {
      "loginAccessPolicies": {
        "administratorsCanLogInAsAnyUser": true
      }
    }
  }
}
```

For Scratch Orgs, please use a `config/project-scratch-def.json` like this:

```json
{
  "orgName": "Browserforce",
  "edition": "Developer",
  "language": "en_US",
  "features": [],
  "settings": {
    "securitySettings": {
      "enableAdminLoginAsAnyUser": true
    }
  }
}
```

For Sandbox and Production orgs, enable the setting using an explicit deployment:

```shell
sf project deploy start --source-dir sfdx-source/settings/Security.settings-meta.xml
```

`sfdx-source/settings/Security.settings-meta.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<SecuritySettings xmlns="http://soap.sforce.com/2006/04/metadata">
    <enableAdminLoginAsAnyUser>true</enableAdminLoginAsAnyUser>
</SecuritySettings>
```

## CustomerPortal-enabled

- 🔗 Salesforce Classic Setup Menu: Customize -> Customer Portal -> Customer Portal Settings (`/_ui/core/portal/CustomerSuccessPortalSetup/e`)
- 👉 Checkbox "Enable Customer Portal"
- 🚀 implemented in [sfdx-browserforce-plugin@0.1.0](https://github.com/amtrack/sfdx-browserforce-plugin/releases/tag/v0.1.0) February 2018
- ✅ supported in Metadata [OrgSettings](https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_orgsettings.htm) `enableCustomerSuccessPortal` since Salesforce API v46.0 (Summer '19)
- ❌ removed in [sfdx-browserforce-plugin@5.0.0](https://github.com/amtrack/sfdx-browserforce-plugin/releases/tag/v5.0.0) July 2025

<img width="494" alt="Screenshot CustomerPortal-enabled" src="https://github.com/user-attachments/assets/b156b11b-a8c5-44c3-99ee-dcb1ca39d0e3" />

Deprecated `browserforce-config.json`:

```json
{
  "$schema": "https://github.com/amtrack/sfdx-browserforce-plugin/blob/v4.8.2/src/plugins/schema.json",
  "settings": {
    "customerPortal": {
      "enabled": true
    }
  }
}
```

For Scratch Orgs, please use a `config/project-scratch-def.json` like this:

```json
{
  "orgName": "Browserforce",
  "edition": "Developer",
  "language": "en_US",
  "features": [],
  "settings": {
    "orgSettings": {
      "enableCustomerSuccessPortal": true
    }
  }
}
```

For Sandbox and Production orgs, enable the setting using an explicit deployment:

```shell
sf project deploy start --source-dir sfdx-source/settings/Org.settings-meta.xml
```

`sfdx-source/settings/Org.settings-meta.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<OrgSettings xmlns="http://soap.sforce.com/2006/04/metadata">
    <enableCustomerSuccessPortal>true</enableCustomerSuccessPortal>
</OrgSettings>
```
