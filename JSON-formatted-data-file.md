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

## Installing the Python numpy module

It's surprisingly difficult to calculate when the daily peak temperature has been reached in real time, as passing clouds and other weather phenomenon can temporarily cause the temperatures to decrease before increasing again and given the right set of circumstances this can prematurely trigger notifications in the app.

A possible way to detect peak daily temperature in real time is by using a [z-score algorithm](https://stackoverflow.com/questions/22583391/peak-signal-detection-in-realtime-timeseries-data/56451135#56451135) and to supply temperature data from loop packets to the algorithm.

So the peak detection algorithm can synthesise loop packet temperature data from archive records on startup, the Python numpy module is required, to install numpy do one of the following:

```
sudo apt update
sudo apt -y install python3-numpy
```

or for PIP based installs:

```
pip install numpy
```

## Running 2 skins in weeWX

To have weeWX create and update both the old CSV formatted data file and the new JSON formatted data file so you can still use the stable app version on Google Play you will need to manually install or copy the existing files from the skins/Inigo directory to a new directory in the skins/ directory, for example skins/Inigo-old.

The files needed in the skin directory is either the [metric skin.conf](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Metric/skins/Inigo/skin.conf) or the [imperial skin.conf](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Imperial/skins/Inigo/skin.conf) and [inigo-data.txt.tmpl](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Metric/skins/Inigo/inigo-data.txt.tmpl).

If you have rainfall data that resets at a different time of day than midnight you also need the [inigo-since.py](https://github.com/evilbunny2008/InigoPlugin/blob/0f10e8336c077c2705cf3d883b878c30328dc5ca/Metric/bin/user/inigo-since.py) file in the bin/user directory.

The alltime.py script is no longer required as the xstats.py script provides that functionality.

You may need to edit the skin.conf file to remove scripts not needed.

## Installing the new Inigo plugin

To install the new Inigo plugin version just run the following command:

```
sudo weectl extension install --yes --config /etc/weewx/weewx.conf https://github.com/evilbunny2008/InigoPlugin/archive/master.zip
```

If you have an offset time for rainfall reset, use the `--since-hour` command line argument on first install.

For 9am use `--since-hour 9`

```
sudo weectl extension install --yes --config /etc/weewx/weewx.conf https://github.com/evilbunny2008/InigoPlugin/archive/master.zip --since-hour 9
```

## Update the inigo-settings.txt file

You need to update the [inigo-settings.txt](https://github.com/evilbunny2008/InigoPlugin/blob/main/inigo-settings.txt) file to have a jsondata= line and the url doesn't need to end in .json.

As with previous versions of the app the URL can be any valid URL that serves the JSON data, such as PHP scripts that enable password protection of your weather data.

Then you will need to re-save the settings in the app again as the app caches settings provided by the settings file.

The same settings file can be used for both the current stable and new beta versions of the app as the beta version use jsondata= for the URL to the data.