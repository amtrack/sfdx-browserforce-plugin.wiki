> [!NOTE]
>
> Fortunately Salesforce has closed some gaps in the Metadata API. 🎉
> 
> Where previously browser automation was needed,
> you can now apply the setting using your Scratch Org Definition File or a deployment. ✅

## Communities

- ❌ removed in `sfdx-browserforce-plugin@5`
- 🔗 Salesforce Setup Page URL: `/lightning/setup/NetworkSettings/home`
- 👉 Checkbox "Enable Digital Experiences"

<img width="809" alt="Untitled" src="https://github.com/user-attachments/assets/c6a8a447-b470-430b-b391-2833b9dd45f3" />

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

```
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
