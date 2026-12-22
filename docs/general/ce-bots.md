---
prev:
    text: About our Staff
    link: /general/staff

next:
    text: Contacting Mods/Admins
    link: /general/ticketing

title: An introduction to our server bots 
description: Built and maintained by our community, these bots are sure to enhance your experience. A brief introduction and their functionality is detailed.
---

# An introduction to our server bots

Built and maintained by our community, these bots are sure to enhance your experience. A brief introduction and their functionality is detailed below.


::: info Note
The Challenge Enthusiasts staff does not manage these bots, and as a result is not responsible for issues with uptime or bugs you may find.
:::

[[toc]]


## CE Assistant

CE Assistant is the bot companion of the Discord server, meant to enhance everyone's experience and automatise tasks that the staff can find tedious to do.

### Registering

__To use most features of the bot, you need to use the ```/register``` command__, alongside the **complete** link to your CE profile, just like if you were posting it to be admitted to our server. You can run it in any channel, as the response is ephemeral (only visible to you).


### Automatic features

The bot synchronises with the site's database every 30 minutes.
Once synced, it posts every relevant change made by staff to public games. 

<sup>\**Icon and game description changes are ignored*</sup>

![A game addition message](/pages/ceassistant_message3.jpg)

Once you're registered, whenever you hit a milestone, clear a [casino roll](/general/details/casino), or clear a T4 game or higher, you will appear in our server's showcase channels.

![Milestone notifications](/pages/ceassistant_message4.png)

### See your stats

By using the ```/profile``` command, you can see a summary of either your stats or anyone else who has registered with the bot.

![Summary](/pages/ceassistant_message1.jpg)
![Recent clears](/pages/ceassistant_message2.jpg)



### Casino rolls

::: info
Casino rolls are limited to our ```#casino``` channel for ease of tracking.
:::

The full criteria, time limits, rewards and cooldowns for every roll are on the [Casino page](/general/details/casino), and the [spreadsheet](https://docs.google.com/spreadsheets/d/1-FUFnYZwT_GoJYdi63y1UAk39XTaErtnyabTmYgaOYo/edit?gid=2116929146#gid=2116929146) holds further detail. In brief:

- Solo rolls are rolled with the ```/solo-roll``` command, from One Hell of a Day (a random T1 game in under 24 hours) up to Russian Roulette (a T5 or higher game).
- Co-op rolls are rolled with the ```/coop-roll``` command: Destiny Alignment, Soul Mates, and Teamwork Makes the Dream Work.
- Russian Roulette is the only roll that is still rolled manually, as it isn't included in the bot yet.

You can attempt any roll, but note that some rolls have requirements before they become available.

Once you clear a casino roll, your name will appear in our casino showcase channel ```#casino-log``` to show off, and you will earn *casino points* depending on the roll cleared to compete in a server-wide leaderboard. You will also earn awards on the site.

::: tip
By using the ```/check-rolls``` command, you will get a link to a website where you can access your current, completed and failed rolls.
![Roll list](/pages/ceassistant_message5.png)

:::

## CE Quiz Bot

This bot is designed to test your knowledge (or your ability to find) trivia regarding games and objectives listed on our site.

Signing up is not required, just jump in at any time!

Only functional in the ```#bot-room``` channel. Type ```!cehelp``` there to get you up to date.

### Timed Quiz
By typing ```!cequiz``` or ```!ceplay```, you'll receive a mysterious image, and asked a question associated with it.
The image can be either a game header or the icon of an objective. You must answer within 30 seconds.

![Question with limited time](/pages/cequiz_message1.jpg)

The questions range between the name of game/objective, the amount of objectives in a game or the amount of CE points the game/objective is worth.

As you answer questions correctly, you will earn (bot-specific) points. Some types of questions award more points than others. If you manage to get 1,000 points, you will get a little award...!

### Image Puzzle

If you visit [cequizimage.com](http://cequizimage.com), you will have the opportunity to see an image split in several hundred tiles. Everyone will see the same image at the same time. For every 25 points earned by anyone with the quiz commands used above, one tile will be flipped over. **The image can be either a game header, or the icon of an objective.**

![Icon fragmented in multiple tiles, with only some shown](/pages/cequiz_message2.jpg)

You can guess what the image is with ```!ceguess``` followed by the name of the game, and if you guess it correctly, the entire image will flip over, and that game/objective will forever be shown on that site with the player who guessed it correctly.

![History of guessers](/pages/cequiz_message3.jpg)

You can only guess its identity once per hour, per person. Once it's guessed correctly, the next image will start being revealed. 

*The points obtained on this mode do not count toward the aforementioned award. It has a separate leaderboard.*