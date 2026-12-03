### One tap setup links

From v2.2.23 the app can be set up by tapping a link on your weather website, so your visitors don't need to type the URL to your inigo-settings.txt file into their phone.

When someone taps the link the app opens and asks them to confirm they want to load the settings, it then shows the URL to the settings file. If they press OK the app saves the settings exactly as if they'd typed the URL in and pressed 'Save Settings'. Nothing is changed unless they press OK.

### The link

The link is made up of the URL to your inigo-settings.txt file, which has to be [URL encoded](https://en.wikipedia.org/wiki/Percent-encoding), inside a weewx://config?url= link.

If your settings file is at https://&lt;example&gt;.com/weewx/inigo-settings.txt you can encode it with:

```
python3 -c 'import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1], safe=""))' https://example.com/weewx/inigo-settings.txt
```

Which gives you `https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt`.

### Recommended: open the app, or Google Play if it isn't installed

Websites aren't able to tell if an app is installed, but most Android browsers (Chrome, Samsung Internet, Edge, Brave, Opera, and others based on Chrome) understand intent:// links. If the app is installed it opens, if it isn't installed the browser takes them to the app on Google Play instead.

```html
<a href="intent://config?url=https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt#Intent;scheme=weewx;package=com.odiousapps.weewxweather;end">
  Set up the weeWX Weather App
</a>
```

Replace `https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt` with your own encoded URL, the rest of the link stays the same.

#### Sending them somewhere other than Google Play

If you'd rather send people who don't have the app to a different page, for example one that links to both [Google Play](https://play.google.com/store/apps/details?id=com.odiousapps.weewxweather) and [F-Droid](https://f-droid.org/packages/com.odiousapps.weewxweather/), add `S.browser_fallback_url=` before `end`. The fallback URL also needs to be URL encoded:

```html
<a href="intent://config?url=https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt#Intent;scheme=weewx;package=com.odiousapps.weewxweather;S.browser_fallback_url=https%3A%2F%2Fexample.com%2Fweewx%2Fget-the-app.html;end">
  Set up the weeWX Weather App
</a>
```

### Plain weewx:// link

Browsers that don't understand intent:// links, such as Firefox, can use the plain link instead. This only works if the app is already installed, if it isn't nothing happens when the link is tapped.

```html
<a href="weewx://config?url=https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt">
  Set up the weeWX Weather App
</a>
```

### Putting it all together

Desktop browsers and iPhones can't open either link, so it's a good idea to also show the URL to the settings file so people can enter it into the app by hand:

```html
<p>
  <a href="intent://config?url=https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt#Intent;scheme=weewx;package=com.odiousapps.weewxweather;end">
    Set up the weeWX Weather App</a>
  (or <a href="weewx://config?url=https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt">open it if it's already installed</a>)
</p>
<p>
  Get the app from <a href="https://play.google.com/store/apps/details?id=com.odiousapps.weewxweather">Google Play</a>
  or <a href="https://f-droid.org/packages/com.odiousapps.weewxweather/">F-Droid</a>, then enter
  <code>https://example.com/weewx/inigo-settings.txt</code> into the settings.
</p>
```

### Notes

- Older versions of the app don't understand these links. The intent:// link sends people with an older version to Google Play so they can update.
- If your inigo-settings.txt uses basic http auth (https://&lt;username:password@example&gt;.com/...) anyone who can see the link can see the username and password, so think twice before putting it on a public page.
- If the URL in the link isn't a http:// or https:// URL the app will show an error and won't change any settings.
- You can test the link from a computer with an Android device plugged in:

```
adb shell am start -a android.intent.action.VIEW -d "weewx://config?url=https%3A%2F%2Fexample.com%2Fweewx%2Finigo-settings.txt"
```