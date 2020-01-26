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