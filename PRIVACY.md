# 1TV privacy policy

Last updated: 5 December 2026

1TV is an IPTV and media player for Windows, Android phones and Google TV. It has no server and no user accounts of its own, and its developer receives none of your data.

## Data on your device

Your sources (including provider logins), favourites, watch progress, settings, downloads and recordings are stored on your device. Provider logins are encrypted with the device's own protection (Windows DPAPI, Android Keystore).

## Sync with Google

Sync is optional. When you choose **Sign in with Google**, 1TV asks for:

- `drive.appdata`: access to a hidden folder in your Google Drive that only 1TV can read. 1TV keeps your synced data there, including your provider logins (one file per device, plus a shared file older versions of 1TV read). The files are encrypted with AES-256-GCM, and the random key that encrypts them is kept in the same folder: the encryption protects a copy of a file on its own, while your Google account protects the folder. Keep 2-Step Verification on for that account. 1TV can't see or change any other file in your Drive.
- `email` and `openid`: your account's email address, shown in Settings so you know which account syncs.

This data goes straight between your devices and your Google account. 1TV doesn't send it anywhere else, and doesn't use it for advertising or anything other than sync. To stop syncing, choose **Sign out** in Settings. To delete the synced data, open Google Drive → Settings → Manage apps → 1TV → Delete hidden app data, then remove 1TV's access at https://myaccount.google.com/permissions.

1TV's use of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

## Other services

To show artwork, descriptions, subtitles and skip-intro times, 1TV sends titles (not your identity) to public services: Cinemeta, Wikidata, TVmaze, OpenSubtitles, TheIntroDB, AniSkip and Jikan. Posters and backgrounds come from Metahub (images.metahub.space), by the title's IMDb ID. When you open a trailer, it plays in YouTube's embedded player (youtube-nocookie.com), so YouTube sees your IP address and which trailer you watch. Streams and guides come from the providers you add. Updates are downloaded from this GitHub repository.

When a provider’s TV guide misses channels, 1TV downloads public guide files from EPGShare01 (epgshare01.online) and IPTV Nexus (dearbulut.github.io). 1TV only downloads files and sends nothing about you. It picks the files for the countries your channels come from, and those sites see your IP address, as any website does. Turn this off in Settings with **Fill missing guides from public guides**.

## Contact

onetv.support@gmail.com
