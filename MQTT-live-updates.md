### How to get MQTT updates working in the WeeWX Weather App

Install the [Aggregated Values](https://github.com/evilbunny2008/AggregatedValues) extension

```sh
sudo weectl extension install -y https://github.com/evilbunny2008/AggregatedValues/archive/refs/tags/v1.2.1.zip
```

Then modify your weewx.conf file, copy from the [weewx-sample.conf](https://github.com/evilbunny2008/AggregatedValues/blob/main/weewx-sample.conf) configuration stanza that exposes all currently supported values in the app.

Next, install the [Since Last Archive Accumulator](https://github.com/evilbunny2008/SinceLastArchiveAccumulator) extension, this tracks rain amounts between archive records.

```sh
sudo weectl extension install -y https://github.com/evilbunny2008/SinceLastArchiveAccumulator/archive/refs/tags/v0.0.6.zip
```

Next, install the [MQTTPublishV2](https://github.com/evilbunny2008/MQTTPublishV2) extension

```sh
sudo weectl extension install -y https://github.com/evilbunny2008/MQTTPublishV2/archive/refs/tags/v2.2.0.zip
```

Then modify your weewx.conf file, copy from the [weewx-smaple.conf](https://github.com/evilbunny2008/MQTTPublishV2/blob/main/weewx-sample.conf) configuration stanza that exposes all currently supported values in the app.

Then restart weeWX

```sh
sudo systemctl restart weewx.service
```

Now update the inigo-settings.txt file with your MQTT server details, if you allow anonymous users to connect leave off the username and password

```
mqtt-url=wss://<mqtt-username>:<mqtt-password>@<mqtt-hostanme>
mqtt-topic=website/stats,website/archive,website/loop
```

Finally in the app open the settings section and then click "Save Settings" and when the screen has reloaded if everything went ok the date/time on the home screen should update every time a new loop packet from your weather station is published to your MQTT server, which can be as often as every 2 seconds.

### Debugging MQTT problems

If the date/time isn't updating, you may need to check what's being published to your MQTT server, I recommend [MQTT Explorer](https://mqtt-explorer.com/) as it's a free cross platform tool that can show data that's been published to various topics.