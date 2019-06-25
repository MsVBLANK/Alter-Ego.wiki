Installation of [[Alter Ego]] is rather complicated. In order to create an environment Alter Ego can facilitate a game, many steps need to be taken. This page will explain them in detail.

## Step 1: Download Alter Ego
First, you need to download Alter Ego itself. If you already have Git, you can clone the repository by entering `git clone https://github.com/MolSnoo/Alter-Ego.git` in Git. If not, you can simply download the ZIP file to your computer.

![](https://i.imgur.com/TCXM8RK.png)

## Step 2: Install Node.js.
If you already have Node.js installed, you can skip this step.

Node.js is the programming language that Alter Ego was coded in. Without installing it to your computer, you won't be able to run Alter Ego. You can install it using the link below. The _LTS_ version should be fine.

https://nodejs.org/en/

## Step 3: Install dependencies
Alter Ego requires a few dependencies in order to run properly. These are things like the [[Discord]] and the Google Sheets API which allow it to facilitate a game.

First, open the Node.js command prompt. It should look like this:

![](https://i.imgur.com/XCTW4B8.png)

Now run the command `cd <the directory you installed Alter Ego in>`. It will take you to that directory. It should look something like this:

![](https://i.imgur.com/z1tVV8H.png)

Now that you're in the directory of Alter Ego, run this command: `npm install`. This will automatically install all of the required dependencies.

## Step 4: Create a Discord bot
