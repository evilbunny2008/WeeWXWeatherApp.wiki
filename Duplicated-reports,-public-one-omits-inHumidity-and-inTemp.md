### Duplicated reports, public one omits inHumidity and inTemp

Because all the database processing was split into the [Aggregate Values extension](https://github.com/evilbunny2008/AggregatedValues), having duplicate reports only requires a tiny amount of CPU time to produce a second, third or even fourth report with many of the values in common.

The weewx-inigo extension has been updated to publish a public version of JSON files without inTemp and inHumidity, and a secondary set that saves the outputted JSON files into a separate directory which can be password protected.

https://github.com/evilbunny2008/weewx-inigo#install-with-a-public-copy-and-a-password-protected-copy-with-indoor-readings

The [MQTTPublishV2 extension](https://github.com/evilbunny2008/MQTTPublishV2) only requires a config change to do this as well
https://github.com/evilbunny2008/MQTTPublishV2/blob/main/weewx-sample.conf