## **Note: this is the Legacy v2 Wiki. The new V3 Wiki can be found at [the Servarr Wiki](https://wiki.servarr.com/sonarr). Sonarr v2 is end of life and not supported.**


- [How does Sonarr find episodes?](#How-does-Sonarr-find-episodes)
- [Why didn't Sonarr grab an episode I was expecting?](#Why-didnt-Sonarr-grab-an-episode-I-was-expecting)
- [Why can't Sonarr see my files on a remote server?](#Why-cant-Sonarr-see-my-files-on-a-remote-server)
- [Does Sonarr require a SABnzbd post-processing script to import downloaded episodes?](#does-sonarr-require-a-sabnzbd-post-processing-script-to-import-downloaded-episodes)
- [How does Sonarr handle scene numbering issues (American Dad!, etc)?](#how-does-sonarr-handle-scene-numbering-issues-american-dad-etc)
- [Why can't Sonarr import episode files for series X? / Why can't Sonarr find releases for series X?](#why-cant-sonarr-import-episode-files-for-series-x--why-cant-sonarr-find-releases-for-series-x)
- [Sonarr grabbed a release, why can't it import it?](#sonarr-grabbed-a-release-why-cant-it-import-it)
- [I see that feature/bug X was fixed, why can't I see it?](#i-see-that-featurebug-x-was-fixed-why-cant-i-see-it)
- [Episode Progress - How is it calculated?](#episode-progress---how-is-it-calculated)
- [I got a pop-up that said config.xml was corrupt, what now?](#i-got-a-pop-up-that-said-configxml-was-corrupt-what-now)
- [How do I access Sonarr from another computer?](#how-do-i-access-sonarr-from-another-computer)
- [Why doesn't Sonarr automatically search for missing episodes?](#why-doesnt-sonarr-automatically-search-for-missing-episodes)
- [I am getting an error: Invalid Newznab URL entered.](#i-am-getting-an-error-invalid-newznab-url-entered)
- [I am getting an error: Database disk image is malformed.](#i-am-getting-an-error-database-disk-image-is-malformed)
- [Why does Sonarr refresh series information so frequently?](#why-does-sonarr-refresh-series-information-so-frequently)
- [Why is there a number above Activity?](#why-is-there-a-number-above-activity)
- [I see log messages for shows I don't have/don't want](#i-see-log-messages-for-shows-i-dont-havedont-want)
- [Seeding torrents aren't deleted automatically](#seeding-torrents-arent-deleted-automatically)
- [Why can't I add a new series?](#why-cant-i-add-a-new-series)
- [I use Sonarr on a Mac and it suddenly stopped working. What happened?](#i-use-sonarr-on-a-mac-and-it-suddenly-stopped-working-what-happened)
- [Why can’t I see episodes or metadata in sonarr which is available on thetvdb?](#why-cant-i-see-episodes-or-metadata-in-sonarr-which-is-available-on-thetvdb)

### How does Sonarr find episodes?  ###
Sonarr's normal behavior is to passively monitor your indexers: It parses the indexer's feed of recently posted content for episodes it knows are wanted. The feed typically includes the 100 most recently posted episodes and by default Sonarr will download the feed every 15 minutes. Because of this, Sonarr is designed to be installed on a system that is running most of the time. However, for indexers supporting 'pages', Sonarr will fetch older pages in the feed in an attempt to cover the gap when it has been offline for a few hours.

Put another way, Sonarr will only find episodes that are newly uploaded to your indexers. It will not actively try to find episodes you want that aired in the past.

**Active searching** (via the indexer's API) is only done in a few situations:
* Clicking the _Automatic_ or _Manual Search_ buttons on a specific episode, season, or series.
* Adding a show using the _Add and Search_ button.
* Using Wanted -> Missing or Wanted -> Cutoff Unmet to do multiple searches.

### Why didn't Sonarr grab an episode I was expecting?  ###
First, make sure you read and understand the section above called _"How does Sonarr find episodes?"_ Second, make sure at least one of your indexers has the episode you were expecting to be grabbed.

1. Click the 'Manual Search' icon next to the episode listing in Sonarr. Are there any results? If no, then either Sonarr is having trouble communicating with your indexers, or your indexers do not have the episode, or the episode is improperly named/categorized on the indexer.

2. **If there are results from step 1**, check next to them for red exclamation point icon. Hover over the icon to see why that release is not a candidate for automatic downloads. If every result has the icon, then no automatic download will occur.

3. **If there is at least one valid manual search result from step 2**, then an automatic download should have happened. If it didn't, the most likely reason is a temporary communication problem preventing an RSS Sync from your indexer. It is recommended to have several indexers set up for best results.

4. **If there is no manual result from a show, but you can find it when you browse your indexer's website** - This is a common problem that is most frequently caused by having an insufficient number of indexers. Different indexers index different content, and not all shows on your indexer may be tagged properly, which would cause Sonarr's search to fail. Having several indexers active is the best solution to this problem.


### Why can't Sonarr see my files on a remote server?  ###
This can be for various reasons, but the most common is, Sonarr is running as a service, which causes one of two things:

1.  Sonarr runs under the SYSTEM account by default which doesn't have access to protected remote file shares.

	**Solutions:**
	- Run Sonarr's service as another user that has access to that share
    	1. Open Control Panel
    	1. Open Administrative Tools > Services (Under the System and Security category if applicable)
    	1. Stop the NzbDrone service
    	1. Open the Properties > Log On dialog
    	1. Change the service user account to the target user account
    	1. Start the NzbDrone service
	- Run NzbDrone.exe using the Startup Folder



2. You're using a mapped network drive (not a UNC path)

	**Solutions:**
	- Change your paths to UNC paths (\\\\server\share)
	- Run NzbDrone.exe via the Startup Folder


### Does Sonarr require a SABnzbd post-processing script to import downloaded episodes?  ###
No. Sonarr will talk to your download client to determine where the files have been downloaded and will import them automatically. [[Sorting and Renaming]]. If Sonarr and your download client are on different machines you will need to use Remote Path Mapping to link the remote path to a local one so Sonarr knows where to find the files.

### How does Sonarr handle scene numbering issues (American Dad!, etc)? ###
Sonarr relies on [TheXEM](http://thexem.de/), a community driven site that lets users create mappings of shows that the scene (the people that post the files) and TheTVDB (which typically follows the network's numbering). There are a number of shows on there already, but its easy to add another and typically the changes are accepted within a couple days (if they're correct). TheXEM is used to correct differences in episode numbering (disagreement whether an episode is a special or not) as well as season number differences, such as episodes being released as S10E01, but TheTVDB listing that same episode as S2017E01.

### Why can't Sonarr import episode files for series X? / Why can't Sonarr find releases for series X? ###
Sonarr relies on being able to match titles, often the scene posts episodes using different titles, eg *CSI: Crime Scene Investigation* as just *CSI* so Sonarr can't match the names without some help. Sonarr maintains a list of problematic series which lets us solve this issue. For anime, it will need to be added to thexem.de, for other series to request a new mapping:

1. Make sure it hasn't already been requested. [Requested Mappings](https://docs.google.com/spreadsheet/ccc?key=0Atcf2VZ47O8tdGdQN1ZTbjFRanhFSTBlU0xhbzhuMGc#gid=0)
2. Make a new request here: [Scene Mapping Request Form]( https://docs.google.com/forms/d/15S6FKZf5dDXOThH4Gkp3QCNtS9Q-AmxIiOpEBJJxi-o/viewform)

*Typically these are added within 1-2 days*

### Sonarr grabbed a release, why can't it import it? ###
The reason it was able to grab the release in the first place was because the indexer returned the tv rage ID for the series and Sonarr was able to match it to that, but that ID is not available during import, so it fails.

### I see that feature/bug X was fixed, why can't I see it?  ###
Sonarr consists of two main branches of code, master and develop, master is released periodically, when the develop branch is stable and develop is for pre-release testing and people willing to live on the edge, if you want to help out testing or want more information on the two branches, please see: [[Release-Branches]]
When a feature is marked as In Develop it will only be available to users running the develop branch, once its been move to Live (in master) it is officially released.

### Episode Progress - How is it calculated?  ###
There are two parts to the episode count, one being the number of episodes (Episode Count) and the other being the number of episodes with files (Episode File Count), each one uses slightly different logic to give you the overall progress for a series or season.

- Episode Count
	- Episode has already aired AND is monitored OR
	- Episode has a file
- Episode File Count
	- Episode has a file

If a series has 10 episodes that have all aired and you don't have any files for them you would have 0/10 episodes, if you unmonitored all the episodes in that series you would have 0/0 and if you got all the episodes for that series, regardless of if the episodes are monitored or not, you would have 10/10 episodes.

### I got a pop-up that said config.xml was corrupt, what now?  ###
Sonarr was unable to read your config file on start-up as it became corrupted somehow. In order to get Sonarr back online, you will need to delete `C:\ProgramData\Sonarr\Config.xml` (Windows), once deleted start Sonarr and it will start on the default port (8989), you should now re-configure any settings you configured on the General Settings page.

### How do I access Sonarr from another computer?  ###
By default Sonarr doesn't listen to requests from all systems (when not run as administrator), it will only listen on localhost, this is due to how the Web Server Sonarr uses integrates with Windows (this also applies for current alternatives). If Sonarr is run as an administrator it will correctly register itself with Windows as well as open the Firewall port so it can be accessed from other systems on your network. Running as admin only needs to happen once (if you change the port it will need to be re-run).

### Why doesn't Sonarr automatically search for missing episodes? ###
There are two times when we would want to have missing episodes searched for, when a new series with existing aired episodes is added and when Sonarr has been offline and unable to find episodes as it normally would. Endlessly searching for episodes that have aired that are missing is a waste of resources, both in terms of local processing power and on the indexers and in our experience catches users off guard, wasting bandwidth.

In v1 of Sonarr we had an opt in backlog search option, often people would turn it on and then get a bunch of old episodes and ask us why, we also had indexers ask why they saw an increase in API calls, which was due to the backlog searching.

In v2 we sat back and thought about it and realized the benefit is not really there, we could try to throttle the searching, but that just draws it out and still does the same thing; hammer the indexer with useless requests. If the episode wasn't there the last time the search was performed, why would it be there now? It would be if it was reposted, but if it was reposted, the automatic process that gets new episodes would see it was posted and act on it.

### I am getting an error: Invalid Newznab URL entered. ###
First make sure you're using the correct URL (with https if applicable), such as: `http://indexer.com`, not `https://indexer.com/api`. If you're still having issues please see [[Newznab]]

### I am getting an error: Database disk image is malformed. ###
This means your sqlite database that stores most of the information for Sonarr is corrupt. There is an excellent guide here to copy the contents from the corrupt database into a new one: http://techblog.dorogin.com/2011/05/sqliteexception-database-disk-image-is.html

If you are using mergerFS you need to remove `direct_io` as sqlite uses mmap which isn't supported by `direct_io` as explained in the mergerFS [docs here](https://github.com/trapexit/mergerfs#plex-doesnt-work-with-mergerfs)

### Why does Sonarr refresh series information so frequently? ###

Sonarr refreshes series and episode information in addition to rescanning the disk for files every 12 hours. This might seem aggressive, but is a very important process. The data refresh from our TVDB proxy is important, because new episode information is synced down, air dates, number of episodes, status (continuing/ended). Even shows that aren't airing are being updated with new information.

The disk scan is less important, but is used to check for new files that weren't sorted by Sonarr and detect deleted files.

The most time consuming portion is the information refresh (assuming reasonable disk access speed), larger shows take longer due to the number of episodes to process.

### Why is there a number above Activity? ###

This number shows the count of episodes in your download client's queue and the last 30 items in its history that have not yet been imported. If the number is blue it is operating normally and should import episodes when they complete. Yellow means there is a warning on one of the episodes. Red means there has been an error. In the case of yellow (warning) and red (error), you will need to look at the queue under Activity to see what the issue is (hover over the icon to get more details).

You need to remove the item from your download client's queue or history to remove them from Sonarr's queue.

### I see log messages for shows I don't have/don't want ###

These messages are completely normal and come from the RSS feeds that Sonarr checks to see if there are episodes you do want, usually these only appear in debug/trace logging, but in the event of an problem processing an item you may see a warning or error. Its safe to ignore the warnings/errors as well since they are for shows you don't want, in the event its for a show you want, open up a support thread on the forums.

### Seeding torrents aren't deleted automatically ###

When a torrent that is still seeding is imported, it is copied or hard linked (if enabled and *possible*) so that the torrent client can continue seeding. In an ideal setup, the torrent download folder and the library folder will be on the same file system and *look like it* (Docker and network shares make this easy to get wrong), which makes hard links possible and minimizes wasted space.

In addition, you can configure your seed time/ratio goals in Sonarr or your download client, setup your download client to *pause* or *stop* when they're met and enable Remove under Completed and Failed Download Handler. That way, torrents that finish seeding will be removed from the download client by Sonarr.

### Why can't I add a new series? ###

In the event that TheTVDB is unavailable Sonarr is unable to get search results and you will be unable to add any new series by searching. You may be able to add a new series by TheTVDB ID if you know what it is, the UI explains how to add it by an ID.

#### Why can't I add a new series when I know the TVDB ID? ####

Sonarr cannot add any series that does not have an English language title. If you try to add a series via TVDB ID that does not have an English title. If no English title exist for that series on TheTVDB it will need to be added (if available).

### I use Sonarr on a Mac and it suddenly stopped working. What happened? ###

Most likely this is due to a MacOS bug which caused one of the Sonarr databases to be corrupted. Follow these steps to resolve:

1. In the Finder, select the Go menu, and the option **Go to Folder...**
2. Enter _~/.config/NzbDrone_ and click the **Go** button to open Sonarr's data folder
3. Move the following files to Trash: **logs.db, logs.db-journal**
4. Attempt to launch Sonarr and see if it works. If so, congrats!
5. If not, then the log DB didn't get corrupted, and it might have been the primary database. You will need to restore from backup.
6. Move the following files to Trash: **nzbdrone.db, nzbdrone.db-journal**
6. Open the Backups folder you see and find the .zip archive with the most recent date. Decompress it. Move everything from the resulting folder into the main Sonarr data folder, over-writing any files.
7. Attempt to launch Sonarr and see if it works. If it does not work, you'll need further support in the forums or IRC channel.

### Why can’t I see episodes or metadata in sonarr which is available on thetvdb? ###

There are various caches in between thetvdb and your sonarr installation. If information was added recently to thetvdb, it can take 24 hours or more to reflect in sonarr.
Please be patient and wait. If you don’t see the information after 36 hours (refresh the series in your sonarr installation to be sure), contact support through one of the the various channels (forums, Reddit, discord).