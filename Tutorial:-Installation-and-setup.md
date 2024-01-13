> **NOTE:** These instructions are for installing Alter Ego using Docker. If you wish not use Docker, please refer to [[Tutorial:-Node-installation]]. These instructions may be outdated.

Installation of [[Alter Ego]] is rather complicated. In order to create an environment in which Alter Ego can facilitate a game, many steps need to be taken. This page will explain them in detail.

## Step 0: System Requirements
### Minimum
* **Architecture**: x86_64 (arm64 Untested)
* **(v)CPU**: 1
* **Memory**: 512 MB
* **OS**: Any that supports Docker
* **Storage**: 10 GB HDD

### Recommended
* **Architecture**: x86_64 (arm64 Untested)
* **(v)CPU**: 2
* **Memory**: 2 GB
* **OS**: Linux (e.g. Debian, Ubuntu, CentOS)
* **Storage**: 20 GB SSD

Although Alter-Ego can run on any system that can run Docker, running it on a Linux VPS is recommended, as performance on Windows and Mac are inferior and can be significantly slower. For instance, the Windows version of Docker relies on virtualization, and therefore suffers a large performance penalty. Some good VPS providers include [Hetzner](https://www.hetzner.com/cloud), [DigitalOcean](https://www.digitalocean.com/pricing), and [Linode](https://www.linode.com/pricing/).

## Step 1: Download Alter Ego
First, you need to download Alter Ego itself. If you already have Git, you can clone the repository by entering `git clone https://github.com/MolSnoo/Alter-Ego.git` in Git. If not, you can simply download the ZIP file to your computer.

![](https://i.imgur.com/TCXM8RK.png)

Downloading Alter Ego as a ZIP file is not recommended however, as that makes it harder to keep your copy of Alter Ego up to date. If you do not already have Git, [install the official GitHub Desktop app](https://desktop.github.com/), and then click File > Clone Repository, then navigate to the URL tab and paste the Alter Ego repository link like so:

![](https://i.imgur.com/u0xB9rt.png)

If you've done it this way, then you can update Alter Ego by clicking the **Pull origin** button in the GitHub Desktop app.

## Step 2: Install Docker
If you already have Docker installed, you can skip this step. Most cloud/VPS providers offer a Docker installation image that saves you time from installing docker yourself. 

Docker is a container management platform that allows users to run applications on their machines regardless of operating system or dependencies. It has very low performance overhead, and provides isolation that improves security.

Although Alter-Ego can be installed bare-metal (i.e. without Docker), this is not recommended.

To install Docker on your system, refer to the link below:

https://docs.docker.com/engine/install/

## Step 3: Create a Discord bot
Now that you have Alter Ego installed, you'll need to create a new Discord bot to bind its functionality to. Navigate to https://discordapp.com/developers/applications/, and once you log in to your Discord account, create a new application. You can call it whatever you like. This example will use an application called "Test Bot". Once you create the application, you'll be taken to a page that looks like this:

![](https://i.imgur.com/DRThFdI.png)

You can ignore this for now. Navigate over to the Bot tab on the left-hand side, then click **Add Bot**. This will bring you to a page like this:

![](https://i.imgur.com/f4fw8xo.png)

On this page, you can change the bot's name, set its profile picture, and a few other things. _Be sure to uncheck the **Public Bot** setting! Alter Ego can only be on one server, so you definitely don't want people inviting it to their own servers!_

In order for Alter Ego to function properly, you _must_ check the three options under the **Privileged Gateway Intents** section, specifically the **Presence Intent**, **Server Members Intent**, and **Message Content Intent**. If you've done this right, it will look like this:

![](https://i.imgur.com/mj2Qx5l.png)

## Step 4: Create a Discord server
Before you can get Alter Ego up and running, you'll have to create a Discord server. You can call it whatever you like, but once it's made, you'll have to set a number of things up.

The easiest way to create a server is using [this template](https://discord.new/bAA3RcSQPNXj). If you decide to use the template, you can skip steps 7 and 8 of this tutorial.

### Enable Developer Mode
You'll have to enable Developer Mode for your account for the next few steps. To do this, navigate to your User Settings in Discord. Open the **Appearance** tab and scroll to the bottom. Under **Advanced**, you'll see a switch labeled **Developer Mode**. Turn it on if it's not already.

## Step 5: Invite your bot to the server
Back on the Discord Developer Portal, click on the **OAuth2** tab on the left-hand side. Scroll down to this section:

![](https://i.imgur.com/eG2rW4e.png)

Check **bot**, then in the box that appears below, check **Administrator**. You should have something that looks like this:

![](https://i.imgur.com/NbnehLI.png)

Finally, copy that URL in the **Scopes** box and open it in your browser. It will take you to a page that looks like this:

![](https://i.imgur.com/k5gESaN.png)

Select the server you just made, make sure **Administrator** is checked, and click **Authorize**.

With that, your bot will join your server! However, it doesn't do anything at the moment. You still need to do a few things.

## Step 6: Create roles
**Note: This step is optional. Only do this step if you decided not to use the server template linked in step 4. Whether you do this step or not, however, ensure that the role that was created when you invited Alter Ego to the server (which was automatically assigned to it) is the second highest role in the list.**

Navigate to the Server Settings, then open the **Roles** tab. You'll need to create several roles and set their permissions.

### @everyone
This should be one of two roles in your server at the moment. Disable all permissions for it. There are some optional permissions you can enable for it, however. Doing this will enable them for every role:
* Embed Links _(optional)_
* Attach Files _(optional)_
* Add Reactions _(optional)_
* Use External Emojis _(optional)_
   * If this permission is not enabled, then any external emojis that are sent in a Room channel, whether by a Player or a [[moderator|Tutorial:-Moderating]], will not be sent in [[spectate channels|Data-Structure:-Player#spectate-channel]]. Instead, they will be replaced with the name of the emoji.
* Use External Stickers _(optional)_
   * Stickers will not show up in spectate channels under any circumstances.


### [Bot name]
This will have been automatically created when you added your bot to the server and will be the name of your bot. You can change the role's name if you wish, but be sure to give enable the following setting:
* Display role members separately from online members

You can leave everything else as it is.

### Hidden
This is a role not required by Alter Ego, but helpful to have. By giving it to certain server members, you can keep them in the server while hiding them from players. This is useful if you want to have secret NPCs in your game. Disable all permissions for it.

### Dead
This is a new role you'll have to create. You can call it whatever you want, but remember that it's supposed to be the role for dead players.
These are the settings you'll need to enable:
* Display role members separately from online members
* Allow anyone to **@mention** this role
* Read Message History

Disable everything else.

### Spectator
This is the role for spectators. Once again, you can call this (and all of the new roles) whatever you like, but the names given here are what's recommended for clarity's sake. Enable these settings:
* Display role members separately from online members
* Allow anyone to **@mention** this role
* Read Message History

Disable everything else.

### Tester
This is the role for testers. This role is only necessary if you use debug mode. For more information, see the article on [[debug mode|Debug mode]]. Enable these settings:
* Allow anyone to **@mention** this role
* Send Messages

Disable everything else.

### Eligible
This is the role for users who allowed to play the game. If a user doesn't have this role, they won't be able to use the play command when you start the game. Enable these settings:
* Allow anyone to **@mention** this role
* Send Messages

Disable everything else.

### Player
This is the role for players in an ongoing game. Users with the Eligible role will be given this role as soon as they use the play command. Enable these settings:
* Display role members separately from online members
* Allow anyone to **@mention** this role
* Send Messages

Disable everything else.

### Headmaster
This role allows a player to move to any room they wish, adjacent or not. This should generally only be given to the host(s) of your killing game, be it Monokuma, Monomi, or anyone else. Enable these settings:
* Display role members separately from online members
* Allow anyone to **@mention** this role
* Send Messages
* Read Message History

Disable everything else.

### Moderator
This is the last role you need to make. This should be given to your [[moderator(s)|Tutorial:-Moderating]], including yourself. Enable these settings:
* Display role members separately from online members
* Allow anyone to **@mention** this role

From here, you have two options: you can either give them the Administrator permission, which automatically gives them all permissions, or grant the following permissions:
* View Channels
* Manage Channels
* Manage Roles
* View Audit Log
* Change Nickname
* Manage Nicknames
* Send Messages
* Embed Links
* Attach Files
* Mention @everyone, @here, and All Roles
* Manage Messages
* Read Message History

Whether you give them Administrator privileges or not depends on whether or not you want any other moderators to be able to do things like change the server name or add emojis. All other permissions are optional.

### Organize roles
A good thing to do is to organize your roles. You can give them special colors if you want, too. An order like this is ideal:

![](https://i.imgur.com/fvi5wb4.png)

**Ensure that the role that was created when you invited Alter Ego to the server (which was automatically assigned to it) is the second highest role in the list.** If it's not, it may have issues with permissions.

## Step 7: Create categories and channels
**Note: This step is optional. Only do this step if you decided not to use the server template linked in step 5.**

There are a number of channels you'll have to create before you can get Alter Ego to work. You can name them all anything you want, but the ones listed here are recommended for clarity's sake.

### Category: Monopad
This category is where you should put all of the important channels that will be viewable to everyone. You can put all kinds of channels here such as rules for the killing game, a list of players and their talents,  [[maps|Map]], etc. Before anything else, though, you'll have to set the permission overrides for this category. Be sure to assign the following roles the listed permission overrides for this category:
* @everyone
    * View Channels: Enabled
    * Send Messages: Disabled
    * Read Message History: Enabled
* Hidden
    * View Channels: Disabled
* Headmaster
    * Send Messages: Enabled
* Moderator
    * Send Messages: Enabled _(only needed if Moderator doesn't have Administrator permission)_

#### Channel: announcements
This channel will be used by the bot in very limited circumstances. If a message is sent in this channel by a player with the Headmaster role, it will be sent to the spectate channels of all players. You can use this channel to post general announcements, announcements from the killing game host (e.g. morning and night announcements, body discovery announcements, etc.), and anything else you want to inform everyone about. You don't need to set any permission overrides for this channel.

### Category: Free Time Events
This category is for people to talk outside of the game. You should set the following permission overrides for this category:
* @everyone
    * View Channels: Enabled
    * Send Messages: Enabled
    * Embed Links: Enabled
    * Attach Files: Enabled
    * Add Reactions: Enabled
    * Use External Emojis: Enabled
    * Read Message History: Enabled
* Hidden
    * View Channels: Disabled

#### Channel: general
This channel is where everyone can talk about anything. The only restriction in this channel should be that no one can meta-game, or reveal information about the game that other players wouldn't have access to (for example, mentioning that someone died even though their body hasn't yet been discovered). You don't need to set any permission overrides for this channel.

#### Channel: spectator-chat
This channel is where dead players and spectators can discuss the game. Meta-gaming here is completely fine, as living players won't be able to see it. You should set the following permission overrides for this channel:
* @everyone
    * View Channel: Neutral
* Dead
    * View Channel: Enabled
* Spectator
    * View Channel: Enabled

#### Channel: testing
This channel is only necessary if you use debug mode. If you do, the startgame and endgame announcements will be made in this channel instead of in general. You should set the following permission overrides for this channel:
* @everyone
    * View Channel: Disabled
* Tester
    * View Channel: Enabled
* Moderator
    * View Channel: Enabled

### Category: Control Panel
This category is for the moderator(s) only. You should set the following permission override for this category:
* Moderator
    * View Channels: Enabled

#### Channel: bot-log
This channel is where Alter Ego will post the time and location in which players perform actions. For example, every time a player moves to another room, it will be posted here. Every time a player inspects an object or item, it will be posted here. Due to the sheer number of messages that will be posted in this channel, it is strongly recommended you mute it.

#### Channel: bot-commands
This channel is the only place where Alter Ego will accept commands from a moderator.

### Category: Rooms
This doesn't have to be a single category, but can in fact be several. A room category is where you'll create all of the channels corresponding with the game's [[Rooms|Data-Structure:-Room]]. The reason you can create multiple categories for this is that Discord only allows a single category to have 50 channels. Since this is too restrictive for the game, Alter Ego allows you to divide the room channels amongst several categories, in whatever way you like. The overall role permissions you set up earlier are configured specifically for the game, so you don't need to set any permission overrides for room categories or the channels that belong to them.

### Category: Whispers
This category is where Alter Ego will create [[Whisper|Data-Structure:-Whisper]] channels. There is only one permission override you should make, but it is optional:
* Player
    * Read Message History: Enabled

### Category: Spectators
This category is where Alter Ego will create and post to spectate channels for each player. These will allow spectators to view the game for any player they choose, seeing everything they see in real time. You should set the following permission override for this category:
* @everyone
    * Send Messages: Disabled
    * Read Message History: Enabled
* Dead
    * View Channels: Enabled
* Spectator
    * View Channels: Enabled

### Other
Any other categories and channels are optional. One good idea is to have a music channel and use a music bot so you can play music in a voice channel that fits the mood of whatever is happening in-game, however this is not necessary.

## Step 8: Create a spreadsheet
Next, you will need to create a spreadsheet for Alter Ego to use. For more information, see the article on [[spreadsheets|Spreadsheet]].

## Step 9: Enable the Google Sheets API
In order for Alter Ego to work properly, you will need to create a new Google APIs project. The easiest way to do that is to navigate to the [Google Workspace project creation guide](https://developers.google.com/workspace/guides/create-project) and follow the instructions. For step 5 under the **Enable a Google Workspace API** section, search for **Google Sheets API**. Assuming you've done this correctly, you should arrive at a page that looks like this:

![](https://i.imgur.com/XhRe8il.png)

## Step 10: Create a service account
In order to allow Alter Ego to make changes to the spreadsheet, you'll need to create a service account for it to use. To do that, navigate to the **Credentials** tab on the left-hand side of the page you were just taken to. Click the **Create credentials** button and select **Service account**. You should be brought to a page like this:

![](https://i.imgur.com/xETtI3t.png)

For the name, enter the bot's name; in this case, it's Test Bot. For the description, enter whatever you like. Next, grant it the "Owner" role. You can skip step 3.

Once your service account is made, you should see it under the **Service Accounts** list. Click on the edit button for the service account, and then click on the **Keys** tab, so that it brings you to a page like this:

![](https://i.imgur.com/XRC8QSC.png)

Click the **Add Key** button and select **Create new key**. Make sure the key type is JSON, then click **Create**. This will download a file to your computer. Don't touch that just yet - there's one thing to do first. Return to the **Service Accounts** page.

## Step 11: Share the spreadsheet
On the Service Accounts page, you should now see the service account you just created. Copy its email address, then head over to the spreadsheet you made earlier.

On the spreadsheet, press the **Share** button. Paste the service account's email address into the dialog box and make sure to give it permission to edit the spreadsheet. You can also do the same with any other moderators you have, if you haven't done so already. Once you've done that, you nearly have everything you need.

## Step 12: Edit credentials file
Open the file you downloaded after creating the service account in any text editor. The file should look something like this:

```
{
    "type": "service_account",
    "project_id": "(CONFIDENTIAL)",
    "private_key_id": "(CONFIDENTIAL)",
    "private_key": "(CONFIDENTIAL)",
    "client_email": "(CONFIDENTIAL)",
    "client_id": "(CONFIDENTIAL)",
    "auth_uri": "https://accounts.google.com/o/oauth2/auth",
    "token_uri": "https://oauth2.googleapis.com/token",
    "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
    "client_x509_cert_url": "(CONFIDENTIAL)"
}
```

In case it wasn't clear, _**almost all of the data in this file is confidential. Don't share it with a single person, and make absolutely sure not to put it online somehow.**_

Open `credentials.json` on your computer. This file is where you're going to put the credentials for both the Discord bot and the service account. Copy and paste this into the file:

```
{
    "discord": {
        "token": ""
    },
    "google": {
        
    }
}
```

Now navigate to the Discord Developer Portal once again and find the application you created earlier. Open the **Bot** tab. Under **Token**, click **Copy**. Paste it inside the quotation marks after "token" in your credentials file. _This token must not be shared with **anyone**, as it grants access to your bot's account._

The next thing to do with your credentials file is add the Google service account credentials. Copy everything within the braces from the service account credentials file and paste it onto the blank line after "google". Make sure everything's indented properly, and if you did everything right, you'll have a file that looks like this:

```
{
    "discord": {
        "token": "(CONFIDENTIAL)"
    },
    "google": {
        "type": "service_account",
        "project_id": "(CONFIDENTIAL)",
        "private_key_id": "(CONFIDENTIAL)",
        "private_key": "(CONFIDENTIAL)",
        "client_email": "(CONFIDENTIAL)",
        "client_id": "(CONFIDENTIAL)",
        "auth_uri": "https://accounts.google.com/o/oauth2/auth",
        "token_uri": "https://oauth2.googleapis.com/token",
        "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
        "client_x509_cert_url": "(CONFIDENTIAL)"
    }
}
```

## Step 13: Fill out settings
One thing you must do before you can run Alter Ego is configure the settings file. For more information, see the article on [[settings|Tutorial:-Settings]].

## Step 14: Edit docker-compose.yml
### Changing time zone
Before running Alter-Ego, you should set the time zone for your container, so that events in the game sync up to your location. In the Alter-Ego directory that you downloaded in step 1, open `docker-compose.yml` in a text editor and you should see something like this:

![](https://i.imgur.com/EGpHK8i.png)

Edit the `TZ` line so that it matches the time zone where the game occurs in. For instance, if you want to set the timezone to London, you would change the line to `TZ=Europe/London`. For a complete list of timezones, refer to this [Wikipedia article](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).

### Pinning version
If you want to pin Alter-Ego to a specific version (so that things don't break when it is updated), it is very simple. In the same file, refer to the line `image: ghcr.io/molsnoo/alter-ego:latest`. By simply changing the tag (e.g. `latest`), you can select a specific version of Alter-Ego that you want to use. 

Head to [this link](https://github.com/MolSnoo/Alter-Ego/pkgs/container/alter-ego) and you will see this page:

![](https://i.imgur.com/d0kFqot.png)

In the `Recent tagged image versions` section, you will see a list of versions (or tags) of Alter-Ego. In most cases, using the newest one is advisable. Pick the version that you want to use, and copy its tag:

![](https://i.imgur.com/JufWFzY.png)

Replace the `latest` tag in the images section of the file with the tag of the version and you will have sucessfully pinned your version of Alter-Ego. For instance, if we use the tag shown above, the image line will read `image: ghcr.io/molsnoo/alter-ego:71cd4a2`.

Save the file and exit.

## Step 14: Run Alter Ego
Finally, you can run Alter Ego. First, make sure that you are in the directory where Alter-Ego is installed. 

In a terminal, run:
```
docker compose up --detach
```

If you did everything right, this is what you'll see:

![](https://i.imgur.com/C6vDdq3.png)

If you run the command `docker logs alterego`, you should see this:
```
(Bot Name) is online on 1 server.
Loaded all commands.
```

Congratulations! You can now use Alter Ego to run a game of the Neo World Program. Good luck!

### Updating Alter Ego
To update the container, simply recreate the container by removing it and re-creating it. If you pinned a version in step 13, you must edit `docker compose.yml` and change the image tag to the [latest version on GitHub](https://github.com/MolSnoo/Alter-Ego/pkgs/container/alter-ego). You can then run the following commands:
```
docker compose down
docker compose up --detach
```

### Docker Commands

To view the status of your container run:
```
docker ps
```
To view the logs of Alter-Ego, run:
```
docker logs alterego
```
To stop the container, run:
```
docker compose stop
```

To start the container after stopping it, run:
```
docker compose start
```

To restart the container, run:
```
docker compose restart
```

For a full reference to Docker Compose, refer to the [official documentation](https://docs.docker.com/compose/).