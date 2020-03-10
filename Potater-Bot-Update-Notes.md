March 2020 Version 1.2.1
=============
Hello everyone. I've been feeling a little down lately due to personal reasons. That, coupled with it being Midterms Month, has prevented me from updating the Potater-Bot any further this month. However, I will get working on it as soon as I can! Right now is probably the best time for me to ask for help from any who wishes to do so. Potater-Bot is still being developed by only me, and I would appreciate it greatly if any additions, pull requests, suggestions were to show up.
The only major news that I can deliver now is that Potater-Bot can now work on multiple servers at once! The code just needs to be running, and the bot should be able to handle itself on any server. If any problems do pop up, feel free to let me know!

As always, thank you for following the development of Potater-Bot!

February 2020 Version 1.2.1
=============
Good morning everyone! This update note is being sent out during 12:07 AM EST so hopefully this will be a welcome gift. Since the previous month's revamping of the _play_ function which now allows the duration of the current song to be seen, we have added three new commands and revisited an underused yet important one! The new commands that the Potater-Bot proudly sponsors are the **loop**, **loopall**, and **dc** commands! Since a how-to for those specific commands haven't been shipped alongside them as of yet, we will spend a little while on them.
* **!loop**

Toggles the looping functionality. Loops the first song in the song queue. This looping cannot be stopped by a simple disconnect. To turn it off, simply call the **loop** function again or turn on **loopall** to loop the entire queue instead. 
* **!loopall**

Toggles the looping functionality of the entire queue. While this is active, the entire queue will loop, with the current song being added to the end of the queue. Note that this command turns off the **loop** command that was previously mentioned.
* **!dc**

Disconnects the bot from the current voice channel that it is connected to. The user calling the disconnect has to be in the same voice channel as the bot (can't give in to the pranksters)!

Those are all the new features that are implemented at the time of this update, but do expect more as we work out others, such as a shuffle command! Now, on to the revisited command: **report**! This was a little used command since much of the functionality of it was not present when we shipped it out. Now, we are happy to say that we can move **report** away from the WIP label and say that it is completed! Report has three levels of warnings. The user will have reported infractions of the BNBR Policy aggregated until the first gate which occurs at the 3rd report. At that time, the user will be muted and given the role of "time out" to signify it so. On the 5th report, the user will be kicked from the server but will be able to rejoin as the lowest level role on the server. On the 8th and final report, the user will be banned from the server and all their messages from the prior 3 days will be erased to preserve the integrity of the server. For those worried about being reported in times of duress, worry not! The reports are refreshed on a monthly basis so as long as you are good for a month, you will be considered rehabilitated and the reports against you will be removed. 

There are much more that we as a team are planning for the future of Potater-Bot but each moment of it is only done through your support! If you want to assist in the creation of our bot, feel free to contact the team. Even words of encouragement or love are very much welcome!

As for now, thank you for following the development of Potater-Bot!

January 2020 Version 1.2.0
=============
Hello again everyone! This isn't a major change but a specific change to a beloved feature: the **play** command. 
The play command now has the ability to tell you the _duration_ of the current song! However, this change has made previous versions of [Jukebox.json](https://github.com/PGreatness/potential-adventure/blob/master/Discord%20Bots/Potater-Bot/Current%20Version/Requests/Jukebox.json) incompatible, so please delete them when updating.

January 2020 Version 1.1.0
=============
Hello everyone! Happy New Year and happy holidays to all who celebrate it so! We have some exciting changes to show you and hope that you find it exciting too! One of the most anticipated and highly sought after features of Potater-Bot is music playing capabilities. Now, we have fixed the music player inside of the bot and you can now easily listen to music. 

**One of the major design changes is in response to some users' complaints about not being able to listen to music while in a voice chat with their fellow server members.** Previously, we had addressed this issue by automatically moving players to the designated Music Voice Channel and playing music there in order to avoid disruptive music. However, based on feedback that we have received, we have chosen to scrap that mentality and instead, allow the music player to play in whichever voice channel you may be in! Now you can listen to music and start destroying those base defenses all at once, what a win!

Some of the functions that were labelled as **WIP** have come out and been fully realized. These include **All the Music commands**. All music commands work as advertised. 

*Note: The Music command __STOP__ has been changed to __SKIP__*

***

The Potater-Bot team is currently looking for volunteers to assist in making Potater-Bot be as useful as possible. If you would like to apply, please reach out to [PGreatness on GitHub](https://github.com/PGreatness). Potater-Bot itself is developed using JavaScript so anyone who has experience in the language is highly recommended to apply. If you are a quick learner and willing to invest a significant portion of time in this project, you are also recommended to apply!

December 2019 Version 1.0.0
=============
Hello and welcome to the first update notes for Potater Bot! Since this is a bulk update note, we will be breezing through most of the new material. This update is very late in the making (2 years!) but nonetheless it will go through many of the new features that Potater Bot has.
**Potater Bot is now alive!**
Potater Bot has made its debut and it is jam packed with exciting commands! Let's go through them.
* **Ping**

This command allows the user to ask Potater Bot for the current ping. The ping is taken from the client side delay that Potater Bot receives between messages. 
* **Info**

The *info* command allows Potater Bot to show a little bit of humanity and let the user know that they are talking to a robot.
* **8ball**

The fun *8ball* command allows the user to ask for a answer to their burning questions. Simply call on the command and provide a question for Potater Bot to guess your future! Maybe once in a while, it'll give you a good surprise in your belfry.
* **Embed**

This cool little command allows you to send an embedded message to the rest of your squadmates! Give a header message and a footer message (separated by "||" without the quotation marks) to send a cool little surprise with your profile picture.
* **Senpai**

Get noticed! Use this to call attention to yourself and feel like people want to talk to you!
* **Game** (Experimental)

The *game* command calls any available mates in the clan to join you in your struggles! If your game is recognized by Discord, you can ask people to join you in the game. Potater Bot will mention the people so they can respond as soon as possible. Currently there is a system to deselect certain people from the list but it works with User Mentions which go against the point. Because of this, it is currently labelled as experimental.
* **How**

One of the two pivotal commands, *how* gives a much more detailed explanation of how exactly to use some of the commands that are available.
* **Help**

The other pivotal command, *help* lets the user see a simple list of all the available commands. Note that there is a modifier available for the higher ranked users.
* **Play** (Experimental)

Start playing some music! You can give the command without any parameters for the top music choice currently or you can give the name of the song you want. Currently the queuing system isn't working since all songs following the first are skipped so it is still experimental.
* **Stop**

Stops the music! Halt the song in its tracks (hah, get it?) or continue to the next song in the queue.
* **Pause**

Pauses the music. If you execute the command again, the show continues on!
* **Tracks**

Displays a list of the tracks that are currently playing. If there's no songs playing, well then bupkis. 
* **Save**

Saves the current tracks that are playing to the user's playlists. If a name is specified after the command, the playlist is saved under that name, otherwise it is saved as *default*.
* **Load**

Loads the playlist specified after the command into the current queue. If no names are given, the playlist saved as *default* is used.
* **Lists**

Shows a list of all the playlists that the user has saved. The name of the playlist is bolded and the songs are indented under the playlist.
* **BNBR**

Displays the BNBR (Be Nice, Be Respectful) Policy that all users automatically accept when joining the server. These are very simple rules to live by to provide a healthy community for all. Follow it!
* **Report** (WIP)

Since we have a policy, we have a way to report incidents of breaching the policy. Breaches will have consequences enacted based on a breaches-per-time-frame method. Reports are reviewed by higher ranked staff and enacted autonomously by the Bot. After a certain time has passed, a breach will simply be removed. Take care though, highly ranked staff can expedite the consequences if they believe that you are abusing the system. However, most of this is still under heavy development so it currently doesn't work like that.
* **Kick** [For Moderators Only]

Kicks user from the server. The kick requires a user to be mentioned and a reason to be given. This reason along with the user kicked will be sent to the channel so that some order of responsibility and accountability can be instilled.
* **Ban** [For Moderators Only]

Bans the user from the server. The ban requires a user to be mentioned and a reason to be given. This instills some order of responsibility and accountability. By default, it's a ban of only 1 day. However, that can be changed if so desired.

That covered all the commands that were available. Now to explain a few things about Potater Bot.

***

Potater Bot works with the server and the people inside the server. The bot collects data in the form of chat logs. This is done whenever someone talks to the bot or in the server. These logs are aggregated by user and stored in a folder labelled as "Chat Logs" as JSON files. Since it can get very large in a populous and active server, it is recommended to clean this folder regularly. However, the bot does not read any files in the folder itself, so there should not be any issues with response because of the folder.

Potater Bot stores the saved playlists of users in a folder called "Playlists" as JSON files named after the user. This folder is read whenever a new playlist is added or a playlist is loaded into the current queue. However, it is not recommended to clean this folder since that would delete any of the playlists that the users had saved.

Potater Bot stores all music requests in a folder called "Requests" under the file "Jukebox.json". This file holds all the musics that had been requested and the link to the music for easier fetching. Although it is not recommended to clean this folder, it can be done without much harm. All this will mean is that the API Account connected to the YouTube API Key will get more requests as the bot restores the requests and links. 

For now, that ends the update notes for December 2019. The team here hopes to see you again very soon as we make it to the New Year. Happy Holidays and a wonderful New Years!