To fetch the TV guide, TV-Maxe connects to a remote server specified in the list settings dialog, which appear every time you save a list in the Channel List editor.

![Channel list editor](http://i.imgur.com/DY3Djvy.png)

If you want to use your own TV guide provider it has to be located on a HTTP server, accesible from public and it must return data as a JSON with the following format:

`[`

   `["07:00", "Good morning, world!", "A short description"],`

   `["08:00", "Hello world!", "Another short description"]`

`]`

Please send the time in the GMT timezone; TV-Maxe will adjust it according to the user's configured timezone.

TV-Maxe application will send the following GET parameters:

* `action` with two possible values: `getGuide` for getting the TV guide list and `getDetails` for getting the details of a selected item in the TV Guide window (deprecated).

* `channel` which is an ID provided in the ["TV-Guide" URL field](http://i.imgur.com/xrJGUaN.png) in channel editor (please note that the field is incorrectly called TV-Guide URL because the channel editor wasn't updated after this was changed in TV-Maxe). You will use this ID to reference the channel for which you should return the TV Guide.

* `date` in DD-MM-YYYY format (e.g. 31-12-2015 or 05-04-2015)

You can get an example of how everything should look here: http://tv-maxe.org/services/epg.php?action=getGuide&channel=10018&date=05-04-2015

You can get the PHP script which I'm using for retrieving TV Guides from Kappa.ro and PORT.ro [from here](http://pastebin.com/T9KnfWmn). If you want to use the version hosted at tv-maxe.org in your channel list, point the TV Guide source URL in the channel editor to `http://tv-maxe.org/services/epg.php` and set the "TV-Guide URL" when you're adding or editing a channel to the PORT.ro channel ID (e.g. 10001 for TVR1) or to the Kappa's channel ID (e.g. `Animal-Planet` for Animal Planet).