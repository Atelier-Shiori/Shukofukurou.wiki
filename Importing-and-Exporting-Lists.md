# Importing from Other Sites
In MAL Library 2.1, you can import lists from other services.

Here are the formats that MAL Library supports:
* MyAnimeList XML Format (generated from the website or export done in MAL Library)
* AniDB JSON (full) Lists.(1)
* Kitsu (Anime only for now).(1)

(1) These import options requires a donation key or an App Store version.

If there are titles that could not be imported, it will show them after the import is complete. You can save the list to a JSON file for inspection.

Import Compatibility

**Fields** |**MyAnimeList XML**|**AniDB XML**|**Kitsu**
:-----:|:-----:|:-----:|:-----:
Watched Episodes|Y|Y|Y
Watched Status|Y|-*|Y
Score|Y|N|Y

* Only completed, plan to watch and watching status. The XML does not contain state/watch status information nor score.

# Export
You can export your list to MyAnimeList XML compatible format. Note that some information that is not exposed by the API will get exported. However, your progress, status, personal tags and scores will get exported.
 