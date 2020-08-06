# Radar URLs

  - [WeatherUnderground - US, Canada, Australia](#weatherunderground----us-canada-australia)
  - [Bureau of Meteorology - Australia](#bureau-of-meteorology---australia)
  - [NiederschlagsRadar - Germany](#niederschlagsradar---germany)
  - [Meteo60 - France](#meteo60---france)
  - [Meteox.com - Europe](#meteoxcom---europe)
  - [Windy.com](#windycom)
  - [RainViewer.com](#rainviewercom)

Below is a list of radar images that have been tested in the app.

## [WeatherUnderground -  US, Canada, Australia](https://www.wunderground.com/weather-radar/)

<img width='300px' src='https://radblast-mi.wunderground.com/cgi-bin/radar/WUNIDS_map?station=071&brand=wui&num=12&delay=75&type=A0Q&frame=0&scale=1&noclutter=0&lat=0&lon=0&label=you&showstorms=0&map.x=400&map.y=240&centerx=18&centery=1165&transx=-350&transy=850&showlabels=1&severe=0&rainsnow=0&lightning=0&smooth=0'>

To get the URL for your area simply go to the radar page on [wunderground.com](https://www.wunderground.com/weather-radar/), choose the country, then pick the radar station you'd like weather information from the drop  down menu or just click it on the radar map.

From there you can click the animate button if you want a time lapse image, rather than just the latest image. You can also pan and zoom in if desired and once you are sure you like the result, scroll to the bottom and right click on the "save image" link and paste that full link in your [settings.txt](https://github.com/evilbunny2008/weeWxWeatherApp/wiki/settings.txt) file.

Some useful defaults include the number of frames, I usually pick 12, and I usually pick .75s for the frame delay, and labels are also useful especially if you want to zoom in.

## [Bureau of Meteorology - Australia](http://www.bom.gov.au)

<img width='300px' src='http://www.bom.gov.au/radar/IDR033.gif'>

You can easily get static images from the Bureau of Meteorology by going to their [radar page](http://www.bom.gov.au/australia/radar/) and selecting the radar you are close to. Once you find a suitable image select 'single image', then right click on the image and copy the URL and put it in your settings.txt file.

All of BoM's radar data is available on Weather Underground, and they can produce animated and zoomed in images not just regional overviews.

## [NiederschlagsRadar - Germany](https://www.niederschlagsradar.de)

<img width='300px' src='https://www.niederschlagsradar.de/image.ashx?type=loop3stunde&lightning=0&jaar=-3&regio=homepage&tijdid=201209281150&time='>

* https://www.niederschlagsradar.de/image.ashx?type=loop3stunde&lightning=0&jaar=-3&regio=homepage

## [Meteo60 - France](https://www.meteo60.fr)

<img width='300px' src='https://www.meteo60.fr/foudre/carte_foudre_blitzortung_france.png'>

* https://www.meteo60.fr/foudre/carte_foudre_blitzortung_france_animation.gif

## [Meteox.com - Europe](http://www.meteox.com)

<img width='300px' src='http://www.meteox.com/images.aspx?jaar=-3&voor=&soort=loop1uur'>

* http://www.meteox.com/images.aspx?jaar=-3&voor=&soort=loop1uur

## [Windy.com](https://windy.com)

<img src='https://github.com/evilbunny2008/weeWXWeatherApp/blob/master/screenshots/windy.com.png'>

 * https://embed.windy.com/embed2.html?lat=-34&lon=151&zoom=11&level=surface&overlay=radar&menu=&message=true&marker=&calendar=&pressure=true&type=map&location=coordinates&detail=&detailLat=-34&detailLon=150&metricWind=km%2Fh&metricTemp=%C2%B0C&radarRange=-1

## [RainViewer.com](https://www.rainviewer.com)

<img src='https://raw.githubusercontent.com/evilbunny2008/weeWXWeatherApp/master/screenshots/rainviewer.com.png'>

 * https://www.rainviewer.com/map.html?loc=-34,151,12&oFa=0&oC=1&oU=0&oCS=5&oF=0&oAP=0&rmt=1&c=0&o=80&lm=0&th=0&sm=1&sn=0