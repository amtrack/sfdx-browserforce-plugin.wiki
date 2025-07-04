# ActivitySettings

- Salesforce Setup Menu: Feature Settings -> Sales -> Activity Settings (`/lightning/setup/HomeActivitiesSetupPage/home`)

<img width="657" alt="Screenshot Activity Settings" src="https://github.com/user-attachments/assets/b53b58b7-17c8-4b04-a14c-7d0a3323c8aa" />

Although the Metadata API has a `ActivitiesSettings.allowUsersToRelateMultipleContactsToTasksAndEvents` field, it is not possible to enable this setting using an API.

> Beginning with API v36.0, this field is read-only in all versions of the API.
>
> Source: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_activitiessettings.htm

# CompanyInformation

- Salesforce Setup Menu: Company Settings -> Company Information (`/lightning/setup/CompanyProfileInfo/home`)

<img width="745" alt="Screenshot Company Information" src="https://github.com/user-attachments/assets/785d74da-c000-4a61-b74b-af0c8e894cdb" />

# CustomerPortal

- Salesforce Classic Setup Menu: Customize -> Customer Portal -> Customer Portal Settings (`/_ui/core/portal/CustomerSuccessPortalSetup/e`)

<img width="505" alt="Screenshot Customer Portal" src="https://github.com/user-attachments/assets/0dd22249-b5b5-41e8-b219-3b297711680c" />
<img width="742" alt="Screenshot Customer Portal Setup" src="https://github.com/user-attachments/assets/08763029-443e-4baa-96af-e1a504766cf5" />

# DensitySettings

- Salesforce Setup Menu: User Interface -> Density Settings (`/lightning/setup/DensitySetup/home`)

Toggle between Comfy and Compact

<img width="1122" alt="Screenshot Density Settings" src="https://github.com/user-attachments/assets/36c526c4-7d65-4bac-a972-c998422e8faf" />

# EmailDeliverability

- Salesforce Setup Menu: Email -> Deliverability (`/lightning/setup/OrgEmailSettings/home`)

> Choose between "No access", "System email only" and "All email"

<img width="297" alt="Screenshot Email Deliverability" src="https://github.com/user-attachments/assets/58195d87-6592-4625-84ba-502d52b86bd6" />

# HighVelocitySalesSetup

- Salesforce Setup Menu: Feature Settings -> Sales -> Sales Engagement -> Sales Engagement Settings (`/lightning/setup/SalesEngagement/home`)

Due to a bug, High Velocity Sales needs to be set up and enabled initially using the UI.
Once set up, it can be configured using HighVelocitySalesSettings Metadata https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_highvelocitysalessettings.htm

<img width="1116" alt="Screenshot Set Up and Enable Sales Engagement" src="https://github.com/user-attachments/assets/a3e37ecc-ea61-4468-bf10-e82646c91fa6" />

# HistoryTracking

Enable/Disable History Tracking on CustomObjects and CustomFields.
This feature specifically closes a gap where you cannot enable field history tracking for custom Person Account fields via the Metadata API.

# HomePageLayouts

Assign Home Page Layouts for Profiles.

- Salesforce Classic Setup Menu: Customize -> Home -> Home Page Layouts (`/setup/ui/assignhomelayoutedit.jsp`)

<img width="474" alt="Screenshot Home Page Layout Assigment" src="https://github.com/user-attachments/assets/f2cd0bf9-e612-4ab8-91f1-dfecb1b88985" />

# LightningExperience

- Salesforce Setup Menu: User Interface -> Themes and Branding (`/lightning/setup/ThemingAndBranding/home`)

Although the Metadata API has a field activeThemeName in LightningExperienceSettings it's not possible to activate any of the standard themes like Lightning and LightningLite or SalesforceCosmos.

<img width="1195" alt="Screenshot Themes and Branding" src="https://github.com/user-attachments/assets/08f7d537-6605-4167-84a3-b469be179426" />

# LinkedInSalesNavigatorSettings

- Salesforce Setup Menu: Feature Settings -> Sales -> LinkedIn Sales Navigator (`/lightning/setup/LinkedInSalesNavigatorPage/home`)

Enable Sales Navigator Integration

<img width="1197" alt="Screenshot LinkedIn Sales Navigator" src="https://github.com/user-attachments/assets/3d8a58ce-88c2-4308-8f5f-7e6ba0ddb303" />

# OmniChannelSettings

- Salesforce Setup Menu: Feature Settings -> Service -> Omni-Channel -> Omni-Channel Settings (`/lightning/setup/OmniChannelSettings/home`)

Enable Status-Based Capacity Model

<img width="726" alt="Screenshot Omni-Channel Settings" src="https://github.com/user-attachments/assets/d214fb58-52be-41ed-8e4f-671cab9d6db9" />

# OpportunitySplits

- Salesforce Setup Menu: Feature Settings -> Sales -> Opportunities -> Opportunity Splits Settings (`/lightning/setup/OpportunitySplitSetup/home`)

Enable and Set Up Opportunity Splits.

Prerequisite: Opportunity Teams must be enabled e.g. by deploying 'Settings:Opportunity' containing `<enableOpportunityTeam>true</enableOpportunityTeam>`.

<img width="880" alt="Screenshot Opportunity Splits Settings" src="https://github.com/user-attachments/assets/4a0b63d2-e4de-4779-a4d9-055be5661c7f" />
