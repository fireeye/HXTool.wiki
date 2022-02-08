## Summary
The HXTool scheduler requires a set of Endpoint Security (HX) API credentials for all tasks, whether scheduled or on-demand - this required for HXTool to be able to process tasks, such as Bulk Acquisition post-processing via Task Profiles. These credentials are stored securely using the Python [keyring](https://pypi.org/project/keyring/) module. You can use the same credentials that you've logged in to the HXTool UI with, though it is recommended to create a separate set of credentials dedicated to the scheduler.

## Configuring Background Credentials
From the HXTool dashboard, select the Admin menu, then select the HXTool Settings sub-menu. You should then see a dialog where you can enter the credentials. Once you've entered the credentials, click Set.
[[background-scheduler-credentials-set.PNG]]

## Removing Background Credentials
From the HXTool dashboard, select the Admin menu, then select the HXTool Settings sub-menu. Once you see the credential dialog, click Unset.
[[background-scheduler-credentials-unset.PNG]]