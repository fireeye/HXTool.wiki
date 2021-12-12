## Summary
Task Profiles provide a way for an analyst to post-process Bulk Acquisition data automatically. HXTool accomplishes this by downloading each host acquisition package, extracting the contents of the package and processing the data based on the configured Task Profile. The resulting data is JSON formatted.

## Available Profiles/Modules
1. File Writer - writes the acquisition data to a single file, one item per line
2. IP Sender - sends the acquisition data to the configured host via TCP or UDP, one item per line. (Can be used with generic TCP/UDP listeners for ingesting the into a SIEM)
3. Helix - send the data to the configured AWS S3 bucket. Designed for use with FireEye Helix, but should work with any bucket monitoring/ingestion solution.
4. Mongo - send the data to the configured MongoDB database. See the [configuration README](https://github.com/fireeye/HXTool/blob/master/README.CONFIG#L50) 