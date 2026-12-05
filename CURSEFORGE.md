# Scrollkeeper

**Latest (1.4.3):** react to board posts with a heart, laugh, fire or wow, get pinged when someone replies, reacts or @mentions you, and shift-click item links into posts. New `/sk tutorial`, a quick tour of how mage scrolls work (thanks Navacado!). Doorways pops up a Teleport button once you're grouped with a door, answers "can I teleport to you?" whispers for you, and knows way more inns. And the Scroll Bag got a big update: scrolls you don't have yet, favorites on top, and banking the ones you can't use yet.

### Thank you to all who downloaded, your data is invaluable! <3

And welcome **Curnil** to the dev team! The scroll icon and Doorways were his ideas, and there's more coming.

A special thanks to Fellow Mage network user **Lofi Frostbeats** (RP-PvP Horde), who shared most of the community's tier 175 odds! And thanks to **Magnus Magoo** for testing the board, Doorways and Fellow Mages with us, and **Count Turbo** for saying "DO IT!" to the board.

I got tired of digging through my bags every time I wanted to decipher a scroll, so I made this. Scrollkeeper puts your whole Comprehension routine for WoW Forever in one window, and it tells you which scrolls will actually raise your skill before you waste them.

The part I'm proudest of though is that it connects mages. Your alts, guildies, friends and everyone else running it help each other out. Most of that stuff no other scroll addon does.

## What it does for you

*   Decipher, Study, Open bundle, Familiar and Imbue, all one click from the same window. Clicking an imbue puts it straight on your weapon, no clicking the weapon after
*   Every scroll gets a skill-up color like professions do (orange, yellow, green, gray), and the Decipher button grabs the best one first
*   **Imbue picks know your spec**: a Frost mage gets a Frost imbue, never a Fire one. If none of your imbues fit your spec, it says so instead of guessing (or flip a setting to always pick the one you use most)
*   Your scrolls are sorted into Imbues, Familiars, Combat, Utility and Upgrades, and the right imbue for the weapon you're holding gets a gold outline
*   **Weapon upgrades:** Coldflame Saber, Narpas Sword and Wit's Edge: what you have, what's missing, and where it drops
*   Study cooldown timer, and it knows when you're standing by a librarian. Both libraries are pinned on the map, and clicking Study anywhere else opens the map to yours
*   A little pop-up when your imbue or familiar wears off, or a few minutes before it does (you pick how many), when you have a scroll for it. Familiar pop-ups only show in dungeons and raids by default, since flight paths take your familiar away (there's a setting for out in the world too)
*   **Key bindings** for "Imbue your weapon" and "Summon a familiar" (your best scroll for each), and they work in combat
*   **Locked chests:** set a key for Khadgar's Unlocking, press it and click the chest. Hover a locked chest and the tooltip tells you which key
*   **Farming plan** (`/sk plan`): how many skill-ups to your next tier, about how many scrolls that is, how long it'll take at your pace, and **where to farm** the tier you need (from everyone's drops, and you can flip through the other tiers too)
*   **Luck log** (`/sk log`): everything your deciphers turned into, tier by tier, your luck next to everyone else's, how often each skill-up color really gave you a point, and yes, it counts how many times you got turned into a sheep
*   **The Codex** (`/sk codex`): every mage scroll tier by tier with what it does, all 40 library books and where they are, and a **Rewards** tab with every librarian reward and how many books (and what level) each one needs
*   **Tutorial** (`/sk tutorial`): a quick tour of mage scrolls from the start, with a Show me button for each part. New mages get it after setup
*   Scroll prices from the auction house on tooltips and in the farming plan. Uses Auctionator or TSM if you have them, or scans for you if you don't
*   **Backups**: save all your Scrollkeeper data as text (`/sk options` > Backup), so wiping WTF doesn't wipe your luck log

## The panel and its buttons

*   Three sizes: Advanced, Simple, or just the title and your skill bar
*   Buttons along the top of the panel for every window, plus the scroll icon and minimap button on/off
*   Turn on the **scroll icon**: a little icon you can put anywhere, and it does the most useful thing right now. In a library it Studies, with a bundle in your bags it opens it, otherwise it deciphers your best scroll (it shows how many you can decipher, green when they still give skill-ups). Right-click it to pop open the panel in your favorite view (thanks Curnil for the idea!). Lost it off screen? Right-click its toggle on the panel
*   Open the panel in combat from the minimap button or the scroll icon. It hides itself in combat and comes back after (you can turn that off), and Escape closes it
*   **Its own settings window** (`/sk options`, the gear on the panel, or right-click the minimap button), and **themes**: Classic, Dark, Darker classic or Modern. Plus **holiday themes** (Hallow's End, Winter Veil, Pilgrim's Bounty...) that arrive over the network when a holiday comes around, no update needed
*   **Modules**: turn off the parts you don't use and their buttons go away
*   A red **?** on every window: point at it for what the window does
*   Shift-click any window's X to close all of them
*   Tons of options. People love options

## Your Scroll Bag

Deciphered scrolls pile up fast. `/sk bag` (or the bag button on the panel) shows every one you own, counted across your bags, bank and mail.

*   Each scroll is **Keep**, **Extra** (more than you want) or **Set aside** (an imbue for a weapon you don't have). Change how many to keep with - and +, or right-click a scroll for keep all, protect, pin and more
*   **Presets** for how many to keep (lean, raid-ready, or keep everything), and save your own with **New preset**
*   Scrolls you don't have yet show too, so you can set keep amounts ahead of time: orange **Wanted**, red **Too low** for your level, gray **Outgrown**. Star your **favorites** and they get their own group on top
*   **Sync bank extras** and **Sync mail extras** work both ways: extras go out, and what your bags are missing comes back in. Turn on auto-sync and it happens when you open the bank or mailbox
*   **Stack**, **Sell extras** at a vendor, and **Deposit set aside** at the bank. Protected scrolls are never sold, mailed or deleted
*   Scrolls you **can't use yet** (too high for your level or Comprehension) can wait in the bank, and chat tells you when they're ready to come back out
*   Right-click the panel's Familiar or Imbue button for all your scrolls of that kind, and star one to **pin** it. Imbues get a pin per weapon, so swapping to a dagger picks your dagger imbue
*   Colored marks on scrolls in your bags, and Keep / Extra / Set aside sections in your bag addon
*   Got a new weapon? It tells you which imbues for it are waiting in your bank or mail
*   Running low on Scroll of Liminal Passage? The panel and Doorways warn you (you pick the number)

## The Fellow Mages board

`/sk board`, or the letter button on the panel (it shows a green count when there's something new). A message board for mages, no website or server, it lives inside everyone's Scrollkeeper.

*   Categories: Notices from the dev team, Portals and doorways, Scrolls wanted, Spare scrolls, Odds and tips, and General. Posts last 7 days, with replies under them
*   **From my bags** writes a Scrolls wanted or Spare scrolls post for you
*   **Reactions** (heart, laugh, fire, wow), **emojis** (type :fire: or pick one), **formatting** (bold, italic, bullets and quotes), and shift-click item links right into posts
*   **Pings** in chat when someone replies to you, reacts, or writes @YourName. Follow any post to get its replies too
*   Search, filters, Your posts, mark your post done, edit or delete your own, hide posts, mute a mage, report a post to the team
*   A green dot by mages who are online right now, and names in class colors
*   Trade, doorway and odds posts stay on your ruleset (you can't trade or group across them anyway). General posts can come from every ruleset if you want. Horde and Alliance have separate boards
*   News from the Scrollkeeper team shows up in chat, signed so nobody else can fake it

## Getting scrolls to the right person

*   **Fellow Mages** (`/sk net`, or right on the panel in Advanced view). Every mage running Scrollkeeper on your ruleset (it says which: "Fellow PvE Mages"), with their skill and which tiers they still need. Mages you've seen this week stay listed (grayed) after they log off, so you can still mail them, and players on another class show their mage. Hover a name to see everything, including how many of the scrolls in your bags they could use. Click to whisper them, Shift-click to drop their name in chat or the mail. Sort by skill, name, or who could use the most of your scrolls (right-click that one to only show those mages).
*   **At the mailbox** there's a list of who could use the scrolls you're carrying: your own mages first, then guildies, friends, group members and other Scrollkeeper mages your mail can actually reach. Click a name and it fills in the mail, attaches their scrolls and writes a short note. It never sends, you still click Send. There's a setting to also offer scrolls you'd still use yourself.
*   **Scroll swap board** (`/sk swap`). See who has spare scrolls you'd level from, and which mages would level from yours. Click a name to whisper them.
*   **In the guild bank** scrolls get a little colored dot if you, one of your mages, or a guildie would get a skill-up from it.
*   **In chat,** when someone links a scroll and asks who needs it, you get a note (only you see it) saying if it's a skill-up for you or your mages, with an \[I'll take it\] button to answer.
*   **Hover any scroll** and it tells you which mages would level from it, on any character.

## Doorways

`/sk doors`: Scroll of Liminal Passage takes you to a group member resting in an inn or a city. Pick a town (they're grouped by zone, with a search box) and Doorways shows who you can go to: Scrollkeeper users who offer to be a door (they invite you, the invite is accepted for you), and anyone else there, with a friendly whisper ready to send (or write your own). It never invites anyone without asking, checks they're still there before you whisper, and marks cities, where everyone is resting. Guildies and friends are listed first, and places you can already teleport to sit at the bottom. Once you're grouped with a door a **Teleport** button pops up, then **Thanks & leave** after. (Another great idea from Curnil!)

*   **Be a door** yourself (off unless you turn it on): Scrollkeeper mages can ask to come to you, and anyone who whispers you something like "can I teleport to you?" gets invited (you pick the words). It says hi in party when they join, and there's a log of who came and went
*   **Map pins** for open doors and inns, with how many doors are open in each town. With Questie installed, every innkeeper it knows gets a pin too
*   Knows Forever's own inns, and learns new ones as people rest in them

## Playing with other people

Everyone running Scrollkeeper shares what each scroll tier really turns into, where scrolls (and which tiers) and librarian books drop, and who needs which scrolls. It also comes with data other players already shared, so the odds aren't empty on day one. Only scroll info is shared, never chat or gold, and you pick how: **Full** (recommended), **Anonymous** (your name isn't shown in anyone's lists), or **None** (nothing sent, so no Fellow Mages or board, but each update's odds still show).

## Alts

Log into your mage once and your other characters know about it. Your rogue's tooltips will say which of your mages can use a scroll, and there's a little window with each mage's skill and Study timer.

## Languages

English, Spanish, French, German, and Simplified and Traditional Chinese. The non-English ones were translated with AI so they'll have mistakes. If you speak one, fixes are super welcome in the [comments](https://www.curseforge.com/wow/addons/scrollkeeper/comments).

## Works with

BetterBags, AdiBags, Baganator, Bagnon and ArkInventory (Scroll Bag sections and marks), Titan Panel and ElvUI data bars, Auctionator, TSM, Questie (inn pins), and Zygor or TomTom waypoint arrows from the map pins. None of them are required.

## Commands

*   `/sk` show or hide the window (on alts: your mages' window)
*   `/sk simple` and `/sk advanced` switch views
*   `/sk options` settings
*   `/sk bag` the Scroll Bag
*   `/sk board` the Fellow Mages board
*   `/sk net` Fellow Mages and the community odds
*   `/sk mail` who could use your spare scrolls
*   `/sk swap` the scroll swap board
*   `/sk doors` Doorways: get somewhere with Scroll of Liminal Passage
*   `/sk codex` the Codex: every scroll, all 40 library books, and the book rewards
*   `/sk tutorial` a quick tour of how mage scrolls work
*   `/sk plan` your farming plan
*   `/sk log` your luck log (`/sk logchat` prints it in chat)
*   `/sk scan` scan the auction house for scroll prices
*   `/sk innscan` learn the inns on the open world map (`/sk innscan all` for every zone)
*   `/sk backup` and `/sk restore` save or bring back all your data
*   `/sk setup` the first-time setup window
*   `/sk demo` try the network features with made-up players
*   `/sk bug` copy a bug report
*   `/sk reset` put the window (and scroll icon) back in the middle
*   `/sk about` version and links

## Helping out

Help, ideas and chat: Scrollkeeper has its own section (#help and #bugs) on the [Mortarworks Discord](https://discord.gg/FcyJtQF74K), where I'm generalwrex (Natop in game). Bugs can still go to the [comments](https://www.curseforge.com/wow/addons/scrollkeeper/comments) or [GitHub Issues](https://github.com/generalwrex/Scrollkeeper/issues).

It's new, so stuff will break. If it does, type `/sk bug`, write what you were doing on the first line, and paste it in the [comments](https://www.curseforge.com/wow/addons/scrollkeeper/comments). Ideas go there too!
