## Summary
The FireEye Endpoint Security (HX) API supports searching (sweeping) an enterprise at scale with OpenIOC formatted indicators. This provides extended search terms beyond what is supported by Endpoint Security's (HX) web UI. Indicators can be built using the [Mandiant OpenIOC Editor](https://fireeye.market/apps/211404).

## Prerequisites
Ensure that your OpenIOC indicator is prepared and that you've set the [Background Scheduler Credentials](https://github.com/fireeye/HXTool/wiki/Background-Scheduler-Credentials). 

## Searching Your Environment
From the HXTool main menu select **Enterprise Search** and then the **OpenIOC Search** sub-item.

[[openioc-menu.png]]


Click **New Search**

[[openioc-newsearch.png]]


New Search Dialog

[[openioc-search.PNG]]

* Give your search a name
* Choose an OpenIOC indicator, either from your computer or one that has been previously uploaded to HXTool
* Configure your schedule, if applicable
* Click **Submit** - your search should show momentarily
* Once your search shows, you can click on the search ID to review hits