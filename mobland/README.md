# MOBLAND MEDIA CENTER — Royal Edition 1.3.0
Kodi 21 Omega (21.3 recommended).

Install the repository ZIP, then Add-ons > Install from repository > MOBLAND MEDIA CENTER Repository > Program add-ons > Mobland Media Center Setup. Install/update 1.3.0 and run Complete setup. Switch to Estuary temporarily before rebuilding an active older Mobland skin, and then select Mobland Media Center in Settings > Interface > Skin.

Version 1.1 added a Mobland Hub, Live Sports section and 12 selected repository entries. Eight verified repository-only manifests are included; the other four are attempted from the publisher's HTTPS URL. Unavailable or insecure entries are reported. Existing repository folders are not overwritten. User confirmation and Kodi Unknown sources are required. The individual video/music add-ons are not automatically installed. Use media only if authorised.

In Mobland Hub, choose Customise home section links to assign an installed add-on or saved favourite folder to Movies, TV Shows, Live TV, Live Sports, Music, Videos or Pictures. Revert each to the native Kodi default at any time.

The repository metadata is in addons.xml. Older packages remain available. Static validation only; no live device/playback test.

Version 1.2 links Music to the official Google YouTube Music Android TV launcher (install from Google Play on Shield) and Live TV to Kodi IPTV Simple Client (native installer; user provides M3U and optional XMLTV). Existing users can run Mobland Hub > Set up Music + Live TV without rebuilding the skin; other section links are retained. The Hub also opens PVR configuration and the Play Store listing. No playlist or streams are included. Offline Kodi API mock tests passed; not tested on real Shield hardware.

Version 1.3 adds a separate Mobland Free TV PVR instance with 12 curated direct free-to-watch HLS channel references (no streams hosted), mapped to current UK1 XMLTV channel IDs. From Mobland Hub select Install / repair Mobland Free TV + EPG, confirm, exit Kodi fully and reopen it. Live TV opens the TV Guide. The guide is loaded and refreshed directly from EPGShare01, with no fabricated schedules. Existing IPTV and other section links are retained. Sources: https://github.com/teleonline/listas/blob/main/README.en.md, https://github.com/Free-TV/IPTV/blob/master/playlists/playlist_uk.m3u8, https://github.com/iptv-org/iptv/blob/master/streams/fr.m3u and https://epgshare01.online/epgshare01/epg_ripper_UK1.txt. See FREE-TV-SOURCES.txt. Stream and guide availability, licensing and region restrictions apply. Mock tests only; not live tested on Shield.
