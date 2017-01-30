Jackett uses yaml definition files for adding new trackers.

The main structure of the yaml file is as follows:

## Main block
Field | Type | Description
------|------|-----------------------
Site | String | The site name.
Settings | List | Available items within settings list include Name, Type, Label
Name | String | Name of the site
Description | String | Short description of the site. i.e. "A music tracker".
Type | String | Describes whether the site is public, private, or semi-private
Language| String| Describes the language used on the site. i.e. en-us, zn-cn, ru-ru, fr-fr, ru-mo
Encoding| String| Describes the encoding used on the site. i.e. UTF-8, windows-1251 etc.
Links| List| List of the available links to access the site. Thepiratebay for example uses https://thepiratebay.org/, https://thepiratesbay.pw/, https://tproxy.pro/.
Caps| Block| The capabilities block outlines what modes of search are available for this site as well as translating the site specific categories into newznab categories. Search, tv-search, and movie-search are common. Refer to the [newsnab](https://github.com/nZEDb/nZEDb/blob/dev/docs/newznab_api_specification.txt) api specification for more information.
Login| Block| Required for private trackers for logging into account. Refer to the login block information below for more info.
Ratio|Block| For private trackers. Ratio block will return your existing ratio on the tracker. Refer to the below.
Search|Block| Main block. Refer to the information below for more info.
Download|Block| For use when the download link is not on the results page. Refer below.

## Search Block
Field | Type|Description
------|-----|------------------------
Path| String| This is added to the link specified in the main block. i.e. browse.php specified here with https://ethor.net/ as the main block link will give total path of https://ethor.net/browse.php
Keywordsfilters| block| Can use the filterblock to remove special characters or words less than a certain number of letters to comply with the search on the tracker. i.e. dreamteam disallows queries with less than or equal to 3 letters, so this can remove them.
Inputs| |
Rows| Block| 
Fields| Block| Each of the rows of the search result has many fields that jackett needs information from. This block provides further filtering to get to each of those pieces of information.



## Fields block
Field | Description
------|-----------------------------
download| Path to the download link. This can be either a magnet or torrent link path.
details| Path to the details for the torrent. 
comments| Path to the comments for the search result.
title| Title of the torrent
description| Description of the torrent
category| Category of the torrent. Use the caps/categories in the header to translate between site the site category name and that of the [nZEDb](https://github.com/nZEDb/nZEDb/blob/dev/docs/newznab_api_specification.txt) categories.
size| Size of the torrent
leechers| Number of leechers on the torrent
seeders| Number of seeders on the torrent
date| Date the torrent was uploaded. Be wary of different formats for different dates. Thepiratebay, for example, uses three different formats depending on the age of the torrent which can cause issues with fuzzytime, which is a utility that jackett uses to turn different representations of date-time into a usable format.
files| Path to the files information. Lists all the files that are within the torrent.
grabs| Number of grabs or snatches of the torrent.
downloadvolumefactor| Counts how much the torrent counts towards your download ratio. Public trackers for example would be 0. As would freeleech on private trackers. 1 for upload which is measured.
uploadvolumefactor| Counts how much the torrent counts towards your upload ratio. Public trackers for example would be 0. As would neutral leech on private trackers. 1 for upload which is measured.
minimumratio| Ratio the torrent needs to be seeded to for it not to be considered a hit and run.
minimumseedtime| How long the torrent needs to be seeded for to not be considered a hit and run (in seconds).
imdb| Path to the imdb link
rageid| Path to the rageid link
tvdbid| Path to the tvdbid link
banner| Path to the banner