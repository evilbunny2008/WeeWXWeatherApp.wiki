## Overview of changes and why

Since the creation of [the weeWX Weather App](https://play.google.com/store/apps/details?id=com.odiousapps.weewxweather) and the [Inigo plugin](https://github.com/evilbunny2008/InigoPlugin/) for [weeWX](https://weewx.com/), the Cheetah template was a CSV based format that had increasingly been expanded over the years from a simple way to pass data relevant to my PHP based hobby weather website, at some point this even included a time period included twice by accident.

With recent app development for temperature notifications there was a real need to predict the peak temperature of the day in real time, this required a major shift in how the data was output from weeWX for the app.

It had become painfully obvious that a major redesign of both the output of the plugin and data handling in the app was the only way forward.

A flexible JSON based formatted file has long been an ideal goal and as of [v2.0.0 of the Inigo plugin](https://github.com/evilbunny2008/InigoPlugin/releases/tag/2.0.0) and [v1.99.108beta of the weeWX Weather App](https://github.com/evilbunny2008/weeWXWeatherApp/releases/tag/1.99.108beta) all the old CSV code is now gone.

The template makes use of loops to create predictable names to reference each item of data, previously it was based on the position of the CSV column which was meaningless to people.

During the process of re-writing the Cheetah template, timestamps are now used instead of trying to manipulate date/time strings.

The big benefit is on the stats screen where text dates previously overlapped, no longer!

## What does this mean in practice?

The good news is you won't lose any data or statistics as that's all held in your weeWX database.

However v1.99.108beta and later versions of the app won't be compatible with the old file format and you need to install the new version of the Inigo plugin as well.

Another piece of good news is that weeWX has global default units and labels, an option that previously wasn't available, previous Inigo plugin versions required packaging multiple variants with metric or imperial defaults for the Cheetah template.

## Installing v2 of the Inigo plugin

The new version of the Inigo plugin makes use of the python numpy module to try and detect the daily peak temperature in real time, to install do the following:

```
sudo apt update
sudo apt -y install python3-numpy
```

or for PIP based installs:

```
pip install numpy
```

To install the new plugin simply run the command below, but take note the stable app version on Google Play can not handle the new format, only 108beta can. You can run both versions at the same time to support both the new and old formats, but you will need to manually install files so installs and reinstalls don't effect each other. The main requirement is the [metric skin.conf](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Metric/skins/Inigo/skin.conf) or the [imperial skin.conf](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Imperial/skins/Inigo/skin.conf) and [inigo-data.txt.tmpl](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Metric/skins/Inigo/inigo-data.txt.tmpl) and the [inigo-since.py](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Imperial/bin/user/inigo-since.py) file if you have rainfall data reset at a different time of day other than midnight. alltime.py is no longer required as the xstats.py script provides the functionality the script provided.

```
sudo weectl extension install --yes --config /etc/weewx/weewx.conf https://github.com/evilbunny2008/InigoPlugin/archive/master.zip
```

If you have an offset time for rainfall reset, use the `--since-hour` command line argument on first install, for 9am use `--since-hour 9`

sudo weectl extension install --yes --config /etc/weewx/weewx.conf https://github.com/evilbunny2008/InigoPlugin/archive/master.zip --since-hour 9

You need to update the [inigo-settings.txt](https://github.com/evilbunny2008/InigoPlugin/blob/main/inigo-settings.txt) file to have a jsondata= line and the url doesn't need to end in .json, as with previous versions the URL can be any valid URL that serves the JSON data such as PHP files that password protect the data and then in the app you will need to save the settings again as the app caches settings provided in the file.

The same settings file can be used for both the new and old versions as the new version looks for a different data URL.