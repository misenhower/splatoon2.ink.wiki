Please feel free to use data from Splatoon2.ink in your own sites/bots/apps/etc!
I don't block people from accessing the site's data except in cases of abuse, excessive requests, etc. (although the site is run through CloudFlare which may apply its own filtering).

If you would like to use the site's data on your own site, Discord/IRC bot, app, etc.:

* **Credit** - If your site, bot, or app is public-facing (i.e., if people other than you can view it), please consider providing a link back to [Splatoon2.ink](https://splatoon2.ink) crediting it as your data source.
* **Access Frequency** - Data on the site is updated once per hour, and maps rotate once every 2 hours, so there isn't much reason to refresh data more frequently than that. Caching is encouraged.
* **User Agent** - Please consider setting a `User-Agent` header for your requests that contains the name of your bot and where I can reach you. This helps in case your bot starts doing something bad like making too many requests since I can contact you before blocking its IP. Set the header to something like `yourbotname/1.0 (+http://example.com)` or include Discord contact info, etc.
* **Hotlinking** - If you're using the data on an extremely busy site, please avoid [hotlinking](https://en.wikipedia.org/wiki/Inline_linking) images and data if possible. (This is kind of subjective, lower-traffic sites are fine.)
* **Free of Charge** - Your app or service must be provided free of charge (i.e., please do not use data from Splatoon2.ink in paid apps).
  * **Ads** - While the use of Splatoon2.ink data within apps/websites/bots/etc. that have ads is not explicitly banned at this time, I would strongly recommend against using ads to avoid unwanted negative attention from Nintendo. You're unlikely to make much money from ads for such a niche product anyway, so they're most likely not worth the detriment to your app's user experience.
  * **Donations** - If you request donations from your users, they must be optional. All features of your app/website/bot/etc. that use data from Splatoon2.ink must be made available freely (i.e., you can't require users to donate to unlock functionality that is powered by Splatoon2.ink).

These terms may change at any time.
If you have any questions please feel free to contact me.

## Data URLs
**Note:** These URLs may change at any time.
I suggest using GitHub's "Watch" feature if you'd like to be notified when the site changes.

* **Schedules:** [`https://splatoon2.ink/data/schedules.json`](https://splatoon2.ink/data/schedules.json)
<br>The main Regular, Ranked, and League Battle schedules.
* **Salmon Run Schedules:** [`https://splatoon2.ink/data/coop-schedules.json`](https://splatoon2.ink/data/coop-schedules.json)
<br>Upcoming Salmon Run schedules and map/weapon data.
* **SplatNet Gear:** [`https://splatoon2.ink/data/merchandises.json`](https://splatoon2.ink/data/merchandises.json)
<br>Gear currently available via SplatNet.
* **Splatfests:** [`https://splatoon2.ink/data/festivals.json`](https://splatoon2.ink/data/festivals.json)
<br>Festival data and results for each region.
* **Splatfest Rankings:** [`https://splatoon2.ink/data/festivals/<region>-<festival_id>-rankings.json`](https://splatoon2.ink/data/festivals/na-5060-rankings.json)
<br>Ranking data for each Splatfest in each region.
<br>Replace `<region>` with the desired region (`na`, `eu`, or `jp`), and replace `<festival_id>` with the ID number for the desired Splatfest.
<br>Example: `https://splatoon2.ink/data/festivals/na-5060-rankings.json`
<br>Ranking data will be available after each Splatfest ends, once the results are available.
* **Timeline:** [`https://splatoon2.ink/data/timeline.json`](https://splatoon2.ink/data/timeline.json)
<br>Contains new weapon availability info (for around 3 days after the weapon is released) and Salmon Run gear data.
* **Locale Data:** Translations for map/weapon/gear names.
  * [English](https://splatoon2.ink/data/locale/en.json)
  * [Spanish](https://splatoon2.ink/data/locale/es.json)
  * [Spanish (Mexico)](https://splatoon2.ink/data/locale/es-MX.json)
  * [French](https://splatoon2.ink/data/locale/fr.json)
  * [French (Canada)](https://splatoon2.ink/data/locale/fr-CA.json)
  * [German](https://splatoon2.ink/data/locale/de.json)
  * [Dutch](https://splatoon2.ink/data/locale/nl.json)
  * [Italian](https://splatoon2.ink/data/locale/it.json)
  * [Russian](https://splatoon2.ink/data/locale/ru.json)
  * [Japanese](https://splatoon2.ink/data/locale/ja.json)

If you have any trouble, you can contact me via [email](mailto:matt@isenhower.com) or [Twitter](https://twitter.com/mattisenhower).

Also, if you build something cool, send me a link, I'd love to see it!