## weeWxWeatherApp -- A weather app for weeWx users

Unlike general weather apps, which get data from third party websites, this app gets data from personal weather stations running [weeWx](http://weewx.com).

## Contents

 - [Screen Shots](#screen-shots)
 - [Concise Instructions](#concise-instructions)
 - [Expanded Installation Instructions](#expanded-installation-instructions)
   - [Preparing weeWx](#preparing-weewx)
   - [Almanac (optional)](#almanac-optional)
   - [Installing the data extension](#installing-the-data-extension)
   - [Settings.txt](#settingstxt)
   - [Restarting weeWx](#restarting-weewx)
   - [Setting up the app](#setting-up-the-app)
   - [Home Screen Widget](#home-screen-widget)
   - [Notes about manual updates](#notes-about-manual-updates)
 - [License](#license)
 - [Credits](#credits)

## Screen Shots

<img width="300px" src="https://github.com/evilbunny2008/weeWxWeatherApp/blob/master/screenshots/Screenshot_20180326-215718.jpg"> <img width="300px" src="https://github.com/evilbunny2008/weeWxWeatherApp/blob/master/screenshots/Screenshot_20180326-215733.jpg"> <img width="300px" src="https://github.com/evilbunny2008/weeWxWeatherApp/blob/master/screenshots/Screenshot_20180326-215809.jpg">
<img width="300px" src="https://raw.githubusercontent.com/evilbunny2008/weeWxWeatherApp/master/screenshots/Screenshot_20180321-104407.jpg"><br>

## Concise Instructions

In case you want the short version, below is the concise steps:

### Step 1, install the data extension for weeWx.
For imperial
```
wget -O data-imperial.tar.gz https://github.com/evilbunny2008/weeWxWeatherApp/releases/download/0.3.9/data-imperial.tar.gz
wee_extension --install data-imperial.tar.gz
```
For metric
```
wget -O data-imperial.tar.gz https://github.com/evilbunny2008/weeWxWeatherApp/releases/download/0.3.9/data-metric.tar.gz
wee_extension --install data-metric.tar.gz
```
### Step 2, Almanac (optional)

If you would like to see moon rise/set in the app, you just need to install pyephem.
```
sudo apt-get -y install python-dev python-pip
sudo pip install pyephem
```

### Step 3, Restarting weeWx
You need to restart weeWx to make the above changes work.
```
sudo systemctl restart weewx
```

### Step 4, create settings.txt
```
wget -O /var/www/weewx/settings.txt https://github.com/evilbunny2008/weeWxWeatherApp/releases/download/0.3.9/settings.txt
sudo nano /var/www/weewx/settings.txt
```
You need to change the settings.txt to provide details about your weather stations. Full details are available [in the wiki](https://github.com/evilbunny2008/weeWxWeatherApp/wiki/settings.txt)

Once you're happy with your changes press ctrl+x to exit and save.

### Step 5, installing the app
You can now get the app from [Google Play](https://play.google.com/store/apps/details?id=com.odiousapps.weewxweather).

On first boot the app will prompt you for the URL to your settings.txt file, this is usually http://&lt;yourdomain&gt;.com/weewx/settings.txt, once entered click save and in a few seconds you should be up and running.

## Expanded Installation Instructions

### Preparing weeWx

Before you can use this app, you need to prepare weeWx with an extension and a meta config file telling the app where to get data and radar images and forecasts. To find out more about setting up and running weeWx, you can find more details on the [weeWx website](http://weewx.com/downloads/).

### Almanac (optional)

There is a python plugin for getting more almanac information beyond the simple sunrise and sunset, for more details on this check out [this link](https://pypi.python.org/pypi/ephem/). To get this add-on simply run the following command to enable it.
```
sudo apt-get -y install python-dev python-pip
sudo pip install pyephem
```

### Installing the data extension

Firstly you need to install the data extension, this will automatically setup the data.txt template and make suitable changes to weewx.conf which will then generate the data.txt file needed by the app. 

For imperial
```
wget -O data-imperial.tar.gz https://github.com/evilbunny2008/weeWxWeatherApp/releases/download/0.3.9/data-imperial.tar.gz
wee_extension --install data-imperial.tar.gz
```
For metric
```
wget -O data-imperial.tar.gz https://github.com/evilbunny2008/weeWxWeatherApp/releases/download/0.3.9/data-metric.tar.gz
wee_extension --install data-metric.tar.gz
```

### Settings.txt

```
wget -O /var/www/weewx/settings.txt https://github.com/evilbunny2008/weeWxWeatherApp/releases/download/0.3.9/settings.txt
sudo nano /var/www/weewx/settings.txt
```
You need to change the settings.txt to provide details about your weather stations. Full details are available [in the wiki](https://github.com/evilbunny2008/weeWxWeatherApp/wiki/settings.txt)

Once you're happy with your changes press ctrl+x to exit and save.

### Restarting weeWx

To make the above changes live you need to restart weeWx.

```
sudo systemctl restart weewx
```

### Setting up the app

Once you install and run the app from [Google Play](https://play.google.com/store/apps/details?id=com.odiousapps.weewxweather) the settings box will appear on first boot asking for the URL to the settings.txt file, if you saved this in the weewx directory this will usually be http://&lt;yourdomain&gt;.com/weewx/data.txt. Simply enter in the URL and click 'Save Settings', the app will then check to make sure the details in settings.txt is valid and will trigger a download of your weather information, once downloaded the app will then display the weather information.

### Notes about manual updates
If you wish to do manual updates you can refresh the app screens by swiping down.

### Home Screen Widget

If you wish to have weather information on your home screen you can do this by pressing and holding on a blank area of your home screen, then select widgets, finally scroll down to weeWx Weather App, and it's a 2x1 widget. If you want up to date weather information you need to allow background downloading enabled in the app, otherwise the widget will only update when the app is running. Auto updates are enabled by default.

## License

Source code is made available under the GPLv3 license, in the hope the code might be useful to others. See [LICENSE](https://github.com/evilbunny2008/weeWxWeatherApp/blob/master/LICENSE) for details.

## Credits

Big thanks to the [weeWx project](http://weewx.com), as this app wouldn't be possible otherwise.

Weather Icons from [FlatIcon](https://www.flaticon.com) and is licensed under [CC 3.0 BY](http://creativecommons.org/licenses/by/3.0/)

[Yahoo! Weather](https://www.yahoo.com/?ilc=401) Forecasts API

This app is by [OdiousApps](https://odiousapps.com).