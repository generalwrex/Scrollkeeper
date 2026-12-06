# Scrollkeeper

## 1.4.4

> New: Scrollkeeper has a home on the Mortarworks Discord, with its own #help and #bugs (link in /sk about).
> Fixed: whispering from Scrollkeeper no longer causes chat errors (Battle.net ones especially).
> The board no longer stutters when it opens, and you can take back all your reactions at once.

- New: Scrollkeeper has a home on the Mortarworks Discord, with its own #help and #bugs. The link is in /sk options > About and /sk about.
- Bug reports now go to #bugs on the Discord or GitHub Issues instead of the CurseForge comments (Report a bug in /sk options > About opens GitHub Issues).
- Board: checking the dev team's signatures now runs a little at a time, so opening a busy board no longer makes the game stutter.
- Board: the category list scrolls when there are many (the old limit of 12 is gone), in the board and when writing a post.
- Board: "Remove my reactions" in a post's menu takes back all of yours at once.
- Fixed: Scrollkeeper could leave the game's chat code "tainted" (errors when whispering, Battle.net ones especially), because it opened the chat box itself. Now whisper buttons print the name as a link: click it to whisper, and Scrollkeeper's message is filled in for you. Shift-click links go into the chat box only when it's already open.

## 1.4.3

Thanks to **Magnus Magoo** for testing the board, Doorways and Fellow Mages with us, **Navacado** for the tutorial idea, and **Count Turbo** for saying "DO IT!" to the board!

> New: react to board posts and replies with a heart, laugh, fire or wow.
> New: /sk tutorial, a quick tour of how mage scrolls work (thanks Navacado!).
> New: get pinged when someone replies, reacts or @mentions you, and shift-click item links into posts.
> New: Doorways pops up a Teleport button once you're grouped with a door, and knows far more inns.
> New: you all use the Scroll Bag a lot, so it got a big update: scrolls you don't have yet, favorites on top, and banking the ones you can't use yet.

- Fixed: on realms whose name doesn't say the ruleset (or is blank), you couldn't post or reply in trade, doorway and odds. Scrollkeeper now also goes by what mages on your realm say, and there's a new setting to pick it yourself (/sk options > Sharing > Your ruleset). It tells you once if it can't tell.
- New: **reactions on the board.** Heart, laugh, fire or wow on any post or reply: pick from the little smiley under it (use as many as you like), click one of yours again to take it back, hover to see who. Only reactions someone used show, and the post list shows them on each post.
- New: **board pings.** A line in chat (with a sound) when someone replies to your post, reacts to it, or writes @YourName. Follow any post from its ••• menu to get its replies too (posts you reply to are followed for you). Each part has its own setting.
- New: **links on the board.** Shift-click items and spells into a post or reply and they show with their icon and color. Items in a post get buttons under it with their tooltip (shift-click to link them in chat). Web addresses are colored, and every post and reply has Copy text in its ••• menu, so you can copy them out.
- Board: mark your own post **done** from its ••• menu when you've traded or found your door (it shows grayed with a check, and there's a setting to hide done posts). **Report** a post or reply to the Scrollkeeper team from the same menu.
- Board: **From my bags** in Scrolls wanted and Spare scrolls writes the post for you: the tiers you need, or the spares you're carrying.
- Board: team notices stay pinned on top of every category, categories get a green dot when there's something new in them, and there are settings for text size and an optional word filter.
- Options: the board has its own page now, /sk options > Fellow Mages board, with all its settings in one place.
- Board: the emoji picker, reaction picker and ••• menus close when you click somewhere else, press Escape, or close the board.
- Fixed: Fellow Mages listed the same mage twice when they were on two alts ("playing Priest" and "playing Rogue"). Now each mage shows once: the mage itself if they're on it, else the alt heard from last.
- Board: a green dot by the names of mages who are online right now, so you know who might answer (a setting).
- New: **a tutorial** (/sk tutorial): a quick tour of mage scrolls from the start (untranslated scrolls and tiers, deciphering, imbues, familiars, Study, library books, Liminal Passage, Fellow Mages), with a Show me button that opens each part. New mages get it after setup.
- New: **Doorways: answer whispers.** While you're a door, anyone who whispers you asking for one ("can I teleport to you?", "liminal pls", "tp to you", "inv pls"...) gets invited by themselves, even without Scrollkeeper. Invite triggers... on Doorways is a little list of the words: it starts with common ones, and you can add, change or remove any of them (Defaults puts them back). Only mages get invited (only mages can use Liminal Passage), and if they're already in your group they get a whisper back telling them to use the scroll. Same limits as always (6 invites in 10 minutes), and it's all in the Doorways log. On by default, off in the options or on Doorways.
- Doorways: when you're a door, you're in the list too (on top, "Your door"), and your town's count includes you, so you can see what others see.
- Doorways: when someone joins to use you as a door, you say hi in party ("Welcome! Use your Scroll of Liminal Passage on me and I'll see you here."). Change it with Greeting... on Doorways ({name} for their name), or turn it off in the options. A second line mentions that Doorways is part of Scrollkeeper (its own setting).
- Doorways: clearer names: "Invite by myself" is now "Skip the pop-up" (with a tooltip saying what it does).
- New: **Doorways log**, right on Doorways under Your door: who asked to come to you, who you invited, whether they joined and left (teleported), problems like declined invites or busy doors, and what they whispered you after (thanks in pink). The same for your own trips.
- Board: the Scrollkeeper team can pin any post to the top of the list (shown with a pin), like a notice.
- Board: done posts sink to the bottom of the list, and turning off "Pin notices" also lets notices sort with the rest.
- Board: a ••• menu on every post too, with Copy text, Follow, Mark as done, Report and the rest.
- Board: each reply has a little ••• menu: edit or delete your own replies (you couldn't before), or hide a reply or mute its author.
- Board: the post list is tidier: just who and when under each title. Hover a post for its tier, ruleset, category, replies and reactions.
- Network: quick things (new posts, reactions, replies) go out ahead of bulk sharing, and once everyone around you is on 1.4.3, several small messages are packed into one, so Scrollkeeper sends fewer messages.
- Clearer message when a post can't be made because of rulesets.
- Real emoji typed or pasted into the board (which the game shows as boxes) turn into our pictures when we have one (🔥 ❤ 😂 and more), and the rest are left out.
- Fixed: mages on very old Scrollkeeper versions (before 1.2.0) from other rulesets showed in Fellow Mages, since they don't say their ruleset. They're now only listed when they're in your guild, group or friends (a setting shows them all).
- Fixed: the board is shared by all your characters, so a post from 1.4.0 (which doesn't say its faction) could show on your other-faction characters. Posts now get the faction they arrived on written on them, and older ones without one stay hidden until catching up brings them back.

## 1.4.2

> Fixed: no more "No player named ... is currently playing." spam from the Fellow Mages board.
> News from the Scrollkeeper team now reaches you right away, not just with updates.
> If something ever breaks, the team can switch it off for everyone until the fix is out.
> Horde and Alliance have separate boards: your posts only ever reach your own faction.
> New: emojis and **formatting** on the Fellow Mages board: type :fire: or pick from the new button.

- Fixed: logging in or pressing Refresh no longer makes mages on 1.4.0 get "No player named ..." spam: catching up asks in a new way that 1.4.0 doesn't answer.
- Fixed: "No player named ... is currently playing." over and over in chat (1.4.0): catching up on the board whispered players it couldn't reach, like mages on another ruleset. Now it only answers mages on your own ruleset, never retries someone who isn't there for 10 minutes, and hides that message for Scrollkeeper's own whispers.
- Board: a Refresh button, to ask other mages for posts you missed.
- Board: posts from other rulesets now reach you even if you were offline when they were posted. Catching up used to only work within your own ruleset; now one mage per ruleset sends its General posts and notices on the channel (trade, doorway and odds posts stay on their own ruleset).
- Board: every post and reply shows the author's ruleset by their name, like [PvE] (gold when it's not yours).
- Board posts and replies only ever show to their author's own faction: Horde and Alliance never see each other's text. (A post says its faction. Posts from 1.4.0 don't, but they can only reach you from your own faction anyway, so they show.)
- Doorways: towns are grouped by continent and zone, each group folding up with a click and showing its open doors.
- Doorways: a search box over the towns. Type a bit of the name or its zone, spelled however ("rogmar", "gadg", "stv" all work).
- Map: Doors and Inns buttons on the world map, next to Scrollkeeper's scroll filter, to show or hide those pins right there.
- Doorways: an innkeeper pin on the map, drawn on top of the game's own inn icon (Inns button on the map, or Map: inns in /sk options): how many doors are open there, and a click opens Doorways on that town. Spots are learned wherever you or a Scrollkeeper door rests, and places that aren't in Doorways' list yet (Forever keeps adding them) get added the same way.
- Doorways: a **Teleport to X** pop-up shows up on its own once you're grouped with a door, so you don't have to find the scroll in your bags. Not resting yet? It offers your mage city teleports and your Hearthstone first, then turns into Teleport once you are. After the teleport it offers **Thanks & leave** (says thanks in party) or **Leave group**. It works however you got there: the Doorways window, your own whisper, or their invite. Drag it anywhere; setting "Doorways: Teleport button pop-up".
- Map: the scroll filter has **Scrolls: none**, to see just doors and inns.
- Scroll Bag: scrolls you can't use yet (deciphered ones above your level, undeciphered ones above your Comprehension) can wait in the bank. At the bank Scrollkeeper asks (or just does it), and when a level or skill-up makes them usable, chat tells you and they come back out at the bank. Setting "Scrolls I can't use yet": ask / by itself / off.
- Scroll Bag: star any scroll as a **favorite**: favorites get their own group at the top. (Pinning a familiar or imbue for the buttons moved to the right-click menu.) Scrolls you have none of show in their categories, so you can set keep amounts before you get them: orange **Wanted**, red **Too low** (your level is too low) and gray **Outgrown** (imbues, combat scrolls and familiars from tiers you're past), each with a chip, plus **Other weapons** to hide imbues for weapons not in your main hand to show or hide them.
- Doorways: with Questie installed (optional), every innkeeper Questie knows gets an inn pin right on them, in every zone (setting "Inns from Questie").
- Board: the dev team can add, rename and take away categories, like Discord channels (**+ Category** under the list, right-click a category to edit it). No limit: the list scrolls. Notices and General always stay, and posts in a removed category show under General. Names show in each poster's class color, since alts of any class post too (setting "Names in class colors").
- Doorways: dungeons and raids no longer count as inns (someone resting inside one made Scarlet Monastery show up). Right-click a learned place in **Where to** to forget it.
- Doorways: in a raid, the Teleport pop-up checks you're in the door's subgroup (the scroll only reaches your own party) and says which group they're in if not. The tutorial now lists what a teleport needs: same party, both resting, mages only.
- Doorways: in a group you don't lead, whispers asking for a door still send the invite (your leader gets it as a suggested invite).
- Doorways: while you're a door and resting, an invite from a **mage** is accepted by itself (setting "Doorways: accept mages' invites"). Anyone else still gets the usual box.
- Fixed: accepting a door's invite could error (PARTY_INVITE_REQUEST, Doors.lua).
- New: **/sk innscan** reads the innkeeper icons on the open world map (**/sk innscan all**: every zone), so Doorways learns where the inns are.
- Doorways: Forever's own inns are in the list now: Powderfuse Port (Riverglades) for everyone, Farholde Keep (Riverglades), Valanaar and Shen'dralas for the Alliance, and Rog'mar (Riverglades) for the Horde.
- Doorways: Nethergarde Keep is gone from the list; it has no inn, so nobody can rest there to be a door. Thanks foundmonster (#5).
- New: **emojis and formatting on the board.** Smiley faces (type :) :D ;) :( <3 and more, or :smile:), plus :fire:, :sheep:, :skull: and other game icons, or pick one from the new button by the text box. **Bold**, *italic*, `code`, ~~strike~~, and - or > at the start for bullets and quotes. Both can be switched off in /sk options > Fellow Mages board.
- New: **news from the Scrollkeeper team** shows in chat once, between updates too (signed by the team, so nobody else can send it).
- New: if a feature ever breaks, the Scrollkeeper team can **switch it off** for everyone until a fix is out; Scrollkeeper tells you in chat when that happens, and when it's back.
- When a new Scrollkeeper is out, the team can say so: if yours is older, you're told once (with Update messages on).
- Better in-game news for each update.

## 1.4.0

> New: the Fellow Mages board (/sk board, or the button on the panel): want or spare scrolls, Liminal doorways, odds and tips, with replies.
> New: holiday themes that arrive by themselves when a holiday comes around (this month: Pilgrim's Bounty).
> Fixed: Sync bank extras now really puts your extras in the bank.

- New: the **Fellow Mages board** (/sk board, the board button on the panel, or the Board button in Fellow Mages). The panel button turns into a letter with a green count when there are new posts. Post what you're after, offer spare scrolls, say where you're opening a Liminal doorway, or share odds and tips. Posts last 7 days, with replies under them.
  - Categories: Notices (from the dev team), Portals and doorways, Scrolls wanted, Spare scrolls, Odds and tips, and General.
  - Trade, doorway and odds posts only reach mages on your ruleset, since you can't trade, group or whisper across rulesets. General posts and notices can come from every ruleset (or just yours: your pick, at the top of the board or in /sk options > Sharing).
  - 3 posts and 30 replies a day each. Whisper an author, hide a post, or mute a mage (just for you). **Edit** or Delete your own posts (edits show as edited).
  - Search the posts, and **Your posts** lists your own. New posts since you last looked are marked **new**.
  - **Filter**: only new posts, no replies yet, has replies, from the dev team, your ruleset, or the last day or 3; and the order (newest post, latest reply, most replies). Your filters are kept.
  - The dev team can take posts down and ban spammers for everyone. Their messages are signed, so nobody else can, and the dev team shows in pink with [dev].
  - No server needed: every Scrollkeeper keeps a copy, and when you log in it asks another mage for what you missed. Posts are only text, never run as code, and only a post's author can change it.
- New: **holiday themes**, the Modern look in holiday colors, like Hallow's End, Winter Veil and Pilgrim's Bounty. They come from the Scrollkeeper team over the network (only colors, signed so nobody else can send them), so new ones show up without an update. Each one can only be picked during its months (by the game's calendar), and when the holiday's over you're back on your everyday theme. Find them in /sk options > Panel; turn them off in /sk options > Sharing.
- Fixed: **Sync bank extras** couldn't put scrolls into the bank ("Couldn't split those items"): it was aiming at your keyring, which Forever numbers the way older games numbered the bank. It now uses the bank's own tabs, and counts all of them.
- The donation link is no longer in the game (Blizzard's add-on rules keep donation requests to the CurseForge page).
- New setting: **Holiday themes automatically**: Scrollkeeper wears the holiday's theme on its own while it lasts (off by default).

## 1.3.2

- The Scroll Bag's bank and mail buttons now work **both ways**, so your bags end up with your keep amount of each scroll:
  - **Sync bank extras** (at the bank): extras in your bags go into the bank, and what your bags are missing comes out of it. Raise a keep amount and click it to get more out (scrolls set to keep all stay where they are).
  - **Sync mail extras** (at the mailbox): on the Send Mail tab it attaches your extras like Mail extras did; on the Inbox it takes what your bags are missing out of your mail (never cash-on-delivery mail).
  - New: **Auto-sync at the bank**, a check right on the Scroll Bag (and in /sk options > Scroll Bag): Sync bank extras runs on its own when you open your bank. Off by default.
  - New setting: **Sync mail automatically** (/sk options > Scroll Bag, off by default).
  - With Auto-sync on and the bank open, changing a keep amount (or the preset) syncs again a second after your last click.
  - The button shows **Syncing...** while it works, then **Synced** or **In sync**, so you can see on the panel when it's done. When there's nothing to sync, it's grayed out and reads **In sync**. Chat says what really changed in your bags ("into the bank: 2 Odd Melon"); auto-sync only speaks up when it moved something.
  - The game's red **"Couldn't split those items"** messages are hidden while the Scroll Bag moves scrolls (a setting, on by default). Moves wait for the last one to land, and if one really won't go, Scrollkeeper stops and says so in chat.
- Fixed: in the Modern theme, a button's hover highlight no longer goes away after a few seconds.

## 1.3.1

- New in the Scroll Bag: **Bank extras**. At the bank, it keeps your keep amount of each scroll in your bags and puts the rest in your bank (Deposit set aside only moves imbues for weapons you don't have). Protected scrolls stay put.
- New: the Scroll Bag shows **how many are in your bags, bank and mail** as numbers, each in its own column with a heading (Bags, Bank, Mail, Keep, Status, All), instead of a colored bar.

## 1.3.0

- New: the **Scroll Bag** (/sk bag, or the bag button on the panel). Every deciphered mage scroll you own in one list, counted across your bags, bank and mail (bank and mail as of your last visit), grouped like the panel with imbues split by weapon.
  - Each scroll is **Keep**, **Extra** (more than you want to keep) or **Set aside** (an imbue for a weapon you don't have). A small bar shows where they are: bags, bank or mail.
  - Change how many to keep right in the list (- and +, click the number for "keep all").
  - **Presets**: Apprentice's Satchel (lean), Battlemage's Kit (plus combat scrolls for raids) and Archivist's Hoard (keep everything). Change any number and save it as **your own preset**; rename or delete yours any time.
  - Filters: All, Extra, Set aside, Bound.
  - Buttons: **Stack** part-stacks, **Sell extras** at a vendor (it asks first), **Mail extras** to your bank alt or anyone (not bound ones), **Deposit set aside** at the bank, and **Delete extras** if you turn it on.
  - **Right-click a scroll** for its menu: keep all or a number, back to the preset's amount, **protect** it (never sold, mailed or deleted), pin it, **don't set it aside** (keep a sword imbue even with no sword), or link it in chat.
  - **New preset** button next to the preset dropdown: saves your keep amounts as a new preset, never over an existing one.
- New: **pins**. Right-click the panel's Familiar or Imbue button (or the imbue/familiar pop-up) for all your scrolls of that kind: click one to use it, click its star to pin it. A pinned scroll is what the button, key binding and pop-up use. Imbues get one pin per weapon kind, so swapping to a dagger picks your dagger imbue. Works in combat too.
- New weapon? Scrollkeeper says which imbues for it are waiting in your bank or mail.
- The "deciphered:" chat line now says what the Scroll Bag makes of it: keep, extra or set aside.
- Deciphered scroll tooltips say how many you have, where, and keep or extra.
- Colored marks on mage scrolls in your bags (green keep, red extra, orange part of the stack is extra, blue set aside, a star when pinned), in the game's bags and in AdiBags (with Keep / Extra / Set aside sections), Baganator, Bagnon, BetterBags and ArkInventory. None of them are needed. Baganator can count your extras as junk if you turn that on.
- Running low on Scroll of Liminal Passage: the panel (and Doorways) warns you at 2 or fewer, and says it once in chat. Set the number (or turn it off) in /sk options.
- All of it has settings in /sk options > Scroll Bag.
- New in /sk options: **Modules**. Turn off what you don't use (Scroll Bag, Codex, Farming Plan, Luck Log, Scroll Swap, Doorways, Fellow Mages) and its button leaves the panel; the rest close up. The Scroll Bag off also stops its bag marks, tooltip and chat notes, and Doorways off stops the Liminal Passage warning.
- Scrollkeeper has **its own settings window** now (/sk options, the gear on the panel, or right-click the minimap button): sections down the left (Panel, Pop-ups, Tooltips and chat, Sharing, Mailbox and auction house, Scroll Bag, Modules, Map, Language, Backup, About), the settings on the right with what each one does. The game's Options > AddOns > Scrollkeeper page has a button that opens it.
- The Scroll Bag has a gear that opens its settings.
- New theme: **Modern**. Flat slate panels, square buttons and boxes with thin borders that light up blue when you point at them, slate-blue section bars.
- New: **Theme** in /sk options > Panel. **Classic** (the game's own gold and stone windows, as always), **Dark** (flat charcoal panels, thin gray borders, no gold) and **Darker classic** (the game's window shapes, darkened, with gray borders and charcoal section bars). It changes every Scrollkeeper window, section bar, row stripe, pop-up and dropdown right away. With "This character's own layout" on, each character can have its own theme.
- **Shift-click the X** on any Scrollkeeper window to close all of them (the panel too, out of combat). Point at an X to be reminded.
- New: a red **?** in the corner of every Scrollkeeper window. Point at it for what the window does and how to use it; click it to keep that open beside the window. Turn them off in /sk options > Panel.
- New: **anonymous usage stats** (opt-in), so we can see which features people use the most and keep those in the best shape. Scrollkeeper counts which windows you open and how long they stay open, which buttons and rows you click, which settings you change, which /sk commands you type, which pop-ups and scroll tooltips show up, and which parts of Scrollkeeper hit an error (just where, never the message), plus which settings differ from the defaults. It also sends your class, faction, game language, Comprehension in steps of 25, how many mages you have, your panel view, and which bag, map and bar addons you use (so we know which ones to support best). That's all: just names and numbers, under a random ID that isn't tied to any character. Never your name, realm, guild, chat, gold, bags or where you are.
- Everyone gets one setup page asking about it (once per account, even if you've done setup before). It's opt-in: off unless you pick Yes. The page can't be skipped, so everyone sees what it is and decides. Closing it with Escape or the X counts as No. Change it any time in /sk options > Sharing. Nothing is sent when Sharing is None.
- Counts are shared every 30 minutes at most, over the same Scrollkeeper network as everything else. Only dev copies keep what they hear, and never who sent it.

## 1.2.5

- Liminal Passage: Elderwild in Hyjal is a place you can rest and be a door (thanks Curnil!).

## 1.2.4

- Fixed: your spec was never read on Forever (its talents are in the new talent system, not the old talent tabs), so imbue picks ignored it. It now goes by the tree you put the most points in.
- Imbue pick: an imbue for your spec always comes first (a Frost mage gets a Frost imbue, even a lower level one), before the one you've used most, and another school's imbue (Flame for a Frost mage) is never suggested. If none of yours fit, the panel says so. Prefer the one you use most? Turn on "Imbue pick: the one I use most" in /sk options.
- Fixed: the mail list's title ran off the side of its box.
- Escape closes the panel, like the game's own windows (out of combat; in a fight the X still closes it).
- The scroll icon is now an action button: in a library with Study ready it casts Study, with a Bundle of Scrolls in your bags it opens it, and otherwise it deciphers your best scroll like before. Its picture and number show which.
- Fixed: the mail list ("Who could use your scrolls") could offer mages on other realms, whom mail can't reach. It now only offers mages a whisper gets through to (or your guild and group): opening the mailbox checks everyone, and whoever answers shows up within a few seconds. The same goes for the offline "seen this week" mages.

## 1.2.3

- New in the Codex: a **Book rewards** tab with every librarian reward as an item link (hover to see it), which ones you've reached, and how many books until the next. The last set takes all 40 books and needs level 50.
- Fellow Mages is up to date as soon as you open the panel: it checks who's still online right away, instead of only when you hover a name.
- Fixed: pressing Shift while a player or another addon's map pin (like Questie's) had its tooltip open could cause a Lua error. Shift now only redraws Scrollkeeper's own scroll tooltips.
- Familiar pop-ups now only show in dungeons and raids (flight paths make your familiar vanish). Want them everywhere? Turn on "Familiar pop-ups outside dungeons and raids" in /sk options.
- Fixed: Fellow Mages could show grayed-out mages from other rulesets (players on older versions who don't say their ruleset). Someone the online check can't reach and whose ruleset is unknown now leaves the list right away, and the offline history only shows mages from your own ruleset.

## 1.2.2

- Thanks to Fellow Mage network user **Lofi Frostbeats** (RP-PvP Horde), who shared most of the community's tier 175 odds. Every mage reading tier 175 scrolls benefits from those deciphers!
- Fixed: hovering a Fellow Mage to check they're online kept whispering them over and over while the tooltip was up.
- Fixed: the game sometimes gives no realm name for a whole session, so Fellow Mages lost its ruleset ("Fellow PvE Mages"), others weren't told yours, and your mage was saved a second time without a realm. Scrollkeeper now remembers each character's realm.
- Fellow Mages: someone playing another class shows in that class's color ("on Warrior" in warrior brown).
- Community odds: scroll icons and colors are loaded after you log in, so the list no longer shows plain names first.
- Waypoints (library pins, the Study button) use Zygor's arrow if you have Zygor, then TomTom, then the game's own pin.
- The map only pins your own faction's library, including spots players shared in the other faction's city (like Stormwind's Royal Library for the Horde).
- Farming plan: with Zygor or TomTom, each zone in Where to farm gets an Arrow button that points you at the spot where the most scrolls dropped.
- Map: scroll (and book) spots close together are grouped into one shaded circle with the total in the middle, instead of a pile of little pins.
- Map: a book for the librarians shows as one book (it sits in one place), not a count of how often it was found. Spots right next to each other are that same book.
- Map: scroll and book spots are smaller, scrolls use the untranslated scroll's own icon, and there's a Map pin size setting (Options > Map).
- Map: when pins sit on top of each other (a library, a book, scrolls), one tooltip shows them all, and clicking still sets the library's waypoint.
- Map: book spots say which book it is, for anyone's finds (shared by item ID, so it's in your language).
- Map: all 40 books for the librarians are on the map (from Wowhead's list). Click one for a waypoint. Book spots players found away from the list are grey: that book may have moved. A find named after a listed book but far from its spot is left off as wrong, unless players find it there more often than at the listed spot (then it probably moved).
- Fixed: any loot with "Journal", "Tome" or "Codex" in its name was saved as a library book spot (two fake books in Hillsbrad). Now only real books count, and the wrong spots are cleaned up.
- Map: a Scrolls button on the map picks which scroll spots show: all, the tiers you still level from, or one tier.
- Map: busier scroll circles are stronger in color, so the hotspots stand out.
- Map: books you've handed in fade out, and a book's tooltip lists which of your characters (any class) handed it in.
- Map: open doors (Doorways) show where they're resting. Click one to open Doorways on them.
- Map: on a continent map, each zone gets one small faint marker with its scroll total.
- Map: scroll spots say which tiers dropped there (from now on, shared with everyone); older spots show the zone's tier mix.
- Fixed: on Forever, a few places used only your first name: Doorways could list you as someone to whisper, the mail note was signed with your first name, and {me} in a custom whisper was short.
- Fixed (non-English clients): the "a Scroll of Comprehension would let you read more" hint and weapon-upgrade scrolls (Saber, Blade, Wit) weren't recognized.
- Less network traffic: when a guildie or group member logs in, your data goes only to your guild or group, not to the whole public channel too. Friends are pinged at most every 2 minutes.
- Your level shows up for others right after you level, not up to 5 minutes later.
- So much community data has come in that it's now stored packed: the shipped data is less than half the size.
- Fixed: the panel's Skill, Ready, Cooldown and "none" labels stayed in English in other languages.
- Doorways says it can be opened after combat, instead of the game blocking it.
- Setup and settings say plainly what sharing sends (only scroll info, never chat, gold, bags or where you are), and Full is marked recommended (None: not recommended). The Simple choice (guild and friends only) is gone: if you had it, you're now on Anonymous, which keeps your name private and still helps everyone.
- With sharing set to None, Scrollkeeper still tells your guild and group which version you run (nothing else) and hears about newer versions, and the update message mentions Wago and WowUp too.
- The imbue and familiar pop-up does it for you: click it to summon your familiar or imbue your weapon. New key bindings (Key Bindings > Scrollkeeper) do the same, even mid-fight.
- New: the Codex (/sk codex, or the book button on the panel). Every mage scroll tier by tier with what it does, how many you have and why it's your pick, plus all 40 library books: where they are (click for a waypoint), which you've handed in, and your next reward.
- Imbues follow your spec: a Fire mage's best imbue is a flame one, Frost a frost one, Arcane an arcane one (by your talent tree with the most points). The panel, the pop-up and the imbue key all use it. Once you've used an imbue or familiar a couple of times, the one you use most becomes your best one (each character learns its own).
- New setting: This character's own layout (Options > Panel). Panel position, size and view, the minimap button, the scroll icon and the pop-up's spot can be different on each character.
- The imbue and familiar pop-up can be moved: Alt-drag it where you like (it remembers).
- Setup helps you set keys for summoning a familiar, imbuing your weapon and Khadgar's Unlocking. It never takes a key you already use. (Mages who did setup before see this page once, if none of those keys are set.)
- Setup asks new mages about the imbue and familiar reminders (wore off, running out, and also in combat). The in-combat choice is in the settings too, off by default.
- Setup: sharing and language are set once for your whole account, so a new character (mage or not) doesn't ask again.
- /sk export is gone: Fellow Mages already share everything over the network, so there's nothing to paste anymore. Thanks to everyone who sent theirs!

## 1.2.1

- **Big network fix.** Every login made every Scrollkeeper user online answer with all their data at once, so the game throttled everyone and most messages (including "I'm online") were silently dropped: with 150+ users in the channel you'd hear 2 or 3. Now who's-online messages go first, data goes out on login and when it changes (not to every login), and sending stays under the game's limit, retrying anything it refuses.
- Fixed: your mages on another realm of the same ruleset (Realm 3 PvE when you're on Realm 1 PvE) were skipped: not offered at the mailbox, and not shown to others when you play another class.

## 1.2.0

- Setup: Advanced comes first, marked recommended.
- Fixed: the setup's language page only showed 5 of the 7 choices (Chinese was cut off).
- Don't have Study yet? The panel says how to get it (hand a library book to your librarian), and the Study button shows them on the map.
- Mages who haven't learned Comprehend Scroll yet show as "not learned yet · needs 1", so others can send them tier 1 scrolls for when they do.
- "Your Stats" is now "Account Stats": it always counted all your characters together.
- New mages: the panel says Comprehend Scroll comes from a mage trainer at level 6, instead of an empty "Nothing to decipher".
- Fixed: whispers, mail and the online check used "Name-Realm 3 PvE" for mages on another realm of your ruleset, which the game doesn't accept, so they looked offline and mail bounced. Same ruleset now means the plain name.
- Fellow Mages says which ruleset it's showing: "Fellow PvE Mages", "Fellow RP-PvP Mages"...
- **Playing another class but have a mage?** Fellow Mages lists you as "on Priest" with your mage's name, skill and the tiers it needs, and the mailbox mails scrolls straight to your mage. (Both players need 1.2.0.)
- **Big fix: Fellow Mages was hiding most of your ruleset.** Mages on the other realms of your ruleset (like Realm 2 PvE when you're on Realm 1 PvE) were treated as unreachable, but connected realms can whisper, mail and group. They all show up now; only the other rulesets (PvP, RP, RP-PvP) and the other faction stay out.
- The mailbox list says it plainly: COD is not endorsed by Scrollkeeper, scroll sharing should be free!
- **Fellow Mages remembers** the last 15 mages you could reach (for a week): offline ones show grayed out with when you saw them, their level and what they need, and the mailbox still offers them your spare skill-up scrolls.
- Mailing scrolls fills in the subject and a short note (what they're for, and to send back any they don't need). Your own subject or note is never replaced.

## 1.1.9

- Fixed: an empty band at the bottom of the Advanced panel.
- **Study away from a library** opens the map on your faction's library (Undercity's Magic Quarter or Stormwind's Wizard's Sanctum) with a waypoint, TomTom if you have it.
- Doorways: places you can already teleport to with your own spell are greyed out at the bottom of the list.
- Doorways: clicking someone the search found checks they're still there first (a quick /who of just them). Moved on? You're told and they leave the list.
- Doorways: the whisper asks if you can group up, they invite you or say ok, and the button turns into **Invite** for when they do. Nobody gets an invite out of the blue.
- **Doorways: write your own whisper** (Whisper text... in the window). Use {place}, {zone}, {name}, {me} and {scroll} (a link to the scroll); Default brings ours back.
- Doorways tags cities (whole city is resting), and people found in one say "resting".
- **Library books:** how many you've handed in (of 40) and the next reward, in chat after each hand-in and on the panel's stats (hover for the rewards).
- The Decipher button says "Stand still to decipher" while you're moving.
- Fixed: Scrollkeeper's hidden channel could take chat channel /1 and push General to /2. It now joins after the game's channels and moves itself to the end if it ever lands before them.
- **Khadgar's Unlocking on locked chests:** set a key in Key Bindings > AddOns > Scrollkeeper ("Use Khadgar's Unlocking"), press it, then click the chest. Mouse over a locked chest and the tooltip reminds you how many scrolls you have and which key to press.
- **Open the panel in combat:** click the minimap button or right-click the scroll icon. (`/sk` still waits for combat to end: the game doesn't let typed commands show it in a fight.)
- **Running-out pop-up:** when your weapon imbue or familiar has 5 minutes left (and you carry a scroll to renew it), a pop-up tells you. Change the minutes or turn it off in Options > Panel, or Shift-right-click the pop-up.

## 1.1.8

Bug fix.

- Fixed: an error about a "secret boolean" (Modules/Farm.lua). The game now hides some player info from addons in places; Scrollkeeper skips it instead of erroring.
- Fixed: Decipher (the button and the scroll icon) now reads the scroll with the best skill-up chance first. It was taking the lowest tier, so a green tier 15 went before an orange tier 50.

## 1.1.7

- **Doorways (/sk doors, or the new button on the panel): getting around with Scroll of Liminal Passage (thanks Curnil for the idea!).** The scroll takes you to a group member resting in an inn or a city. Pick a town (neutral ones first; capitals you can already teleport to are greyed out) and Doorways shows who you can go to:
  - Scrollkeeper users who offer to be a **door**: click one, they invite you, and the invite is accepted for you.
  - Anyone else in that zone: people standing in the town come first. Click one for a ready-made whisper asking for an invite (you press Enter to send it), and their invite is accepted for you. They don't need any addon.
  - Guildies and friends are tagged and listed first.
  - Your Liminal Passage count and its auction house price at the top (hover for the scroll, Shift-click to link it).
  - One button does the next step: ask, **Teleport**, then **Leave group**.
- Be a door yourself: tick "Be a door" (off unless you turn it on). Mages who ask get a pop-up, or tick "Invite by myself" to skip it.
- The scroll icon's frame shows the skill-up color of the scroll a click would read (orange, yellow, green, or gray when it won't give a point), and its tooltip says it too.
- Fixed: /sk demo showed no made-up mages since 1.1.6.

## 1.1.6

Bug fix: Fellow Mages was listing mages you couldn't actually reach.

- **Fellow Mages knows who's really online.** Hover a name and Scrollkeeper quietly checks: if they've logged off, the name turns gray and drops off the list after a few minutes (Options > Sharing > "Keep offline mages for", 5 by default). Mail still reaches them, whispers won't.
- Players from other servers (the shared channel reaches all four) and the other faction don't show up in Fellow Mages, the swap board or the mailbox list any more, since you can't whisper, mail or trade with them. Their shared odds and drop spots still count.

## 1.1.5

- **Thank you!** Seriously, everyone downloading this and sharing your scroll data is what makes the odds and drop spots actually useful. There's a little thank-you in chat the first time you open the panel.
- **Backups.** Options > Scrollkeeper > Backup (or `/sk backup`) gives you all your Scrollkeeper data as text, so if you ever have to wipe WTF you don't lose your luck log, drops, settings and all that. `/sk restore` (or the Restore button) puts it back.
- **Chinese!** Simplified and Traditional Chinese (AI translated, fixes welcome). Shows up by itself on Chinese game clients.
- Familiars and the scroll categories (Imbues, Familiars...) now work in every language, not just English. They go by the item and spell, not the English name.
- Where to farm uses everyone's shared drops now, not just yours, and has tier icons: the one you need is picked and framed in gold, click another to look at it (drop tiers are shared from this version on, so it fills in as people play).
- New mailbox setting: also offer scrolls you'd still use yourself, marked "you'd use too".
- The imbue/familiar pop-up's hint is one short line now.
- **Luck Log window.** `/sk log` (or the dice button) shows what your deciphers turned into, tier by tier, with your % next to everyone's, and how often each skill-up color really raised your skill. `/sk logchat` still prints it in chat.
- **Window buttons at the top of the panel** for the Farming Plan, Luck Log, Scroll Swap and Fellow Mages, in every view. They took the spot of the "0 ready" line, since the Decipher button already says that.
- A minimap button on/off toggle on the panel, next to the scroll icon one.
- The "newer version is out" chat line says to update on CurseForge, and there's a setting to turn it off.
- **The scroll icon deciphers now.** Click it to decipher your best scroll (skill-ups first) without opening anything. Right-click opens the panel, Shift-drag moves it.
- A yellow **!** at the top of the panel (with a news line next to it in Advanced view) tells you about changes to how things work. Hover it for more, click to print it in chat, right-click to hide it.
- Lost the scroll icon off screen? Right-click its toggle on the panel (or `/sk reset`) to put it back in the middle.
- Clicking an imbue scroll on the panel puts it right on your main-hand weapon, no clicking the weapon after.
- Advanced view: Fellow Mages gets more room. Your Stats is shorter, since the Luck Log, Plan and Swap have their own windows now.
- The network list is now "Fellow Mages": only mages, with the full name on top and their skill, what they need and weapon upgrades underneath. Hover a name for more (and how many of your scrolls they could use), click to whisper, Shift-click to put the name in chat or mail. Little icons in its header sort it by skill, name, or who could use the most of your scrolls. Right-click the scroll icon to only show mages who could use yours.
- Community odds tiers are scroll icons now. Community odds put standard scrolls (Scroll of Strength and such) in one row. Hover it to see each one with its count, or turn on the setting to list them one by one. Hovering any scroll there shows its count too.
- Scroll of Liminal Passage is now known as a tier 50 result (your deciphers turned it up, it isn't in any guide).
- Community odds no longer count loot that showed up while deciphering (like a recipe or water) as a scroll result. The luck log ignores it too.
- Scrollbars in the lists (odds, Fellow Mages, plan, swap) and on Your Scrolls actually scroll now when you drag them or use the mouse wheel.

## 1.1.4

- **Sharing is one dropdown now** (in setup and in the settings): Full, Anonymous, Simple or None.
  - Full: everyone online, with your name. Same as before.
  - Anonymous: your scroll data still counts for everyone's odds and drop spots, but you won't show up in anyone's network list, swap board or mailbox list (so nobody can mail you scrolls from them either).
  - Simple: just your guild, group and friends.
  - None: turns off the whole network.
- The Network list shows how many anonymous players are around ("Anonymous +3 players"), so they still count even without names.
- The panel and the Network window show which sharing mode you're on now, instead of just "on".
- New little pop-up when your weapon imbue or familiar falls off and you've got a scroll for it. Click it to open the panel. Never in combat, and it won't nag more than once every 5 min. You can turn it off in the settings (Panel > Imbue and familiar pop-up), or just shift-right-click the pop-up.
- **Plan window.** The note button on the panel (where the network button was, the network list is on the Advanced panel anyway) or `/sk plan`. Your Comprehension at the top, then your next goal, about how many scrolls and how long, and **Where to farm**: the zones where you've found the tier you should be reading (tier 50 scrolls if that's your tier). Starts counting tiers from this version, so until you've looted some it shows all tiers. Click a zone to open it on the map. Works out the scroll count one skill point at a time, since low tiers go gray as you level.
- At the AH there's a **Plan** button on the Buy tab (with Scan scrolls). It opens the plan docked next to the AH, showing just AH stuff: the scrolls you'd still level from and their buyout price. Sort by price, tier or name (click again to flip it), and click a scroll to search for it. It never buys anything.
- If you have **Auctionator or TSM**, Scrollkeeper just uses their prices and doesn't scan the AH itself. If you don't, hit Scan scrolls (the plan asks if you want to when you open it at the AH, say no and it leaves you alone).
- AH prices: bid-only auctions don't count anymore (they made some scrolls look like they cost 5 copper). Old saved prices get cleared once so you start fresh.
- The Scrollkeeper title lines up with the "ready" line under it now.
- Your Scrolls on the panel: the last icon in a row isn't hidden behind the scrollbar anymore.
- **Fixed deciphers not getting logged** (they never showed up in your odds or counts, a lot of the time with higher tier scrolls). It now goes by the scroll leaving your bags plus the "You receive item" message, so it doesn't miss them. Sorry about that!
- `/sk swap` opens on the first try now (it used to need two).
- Scroll links don't get chopped in half across two lines anymore (the "best you have" reminders on the panel, and the tooltips).
- Community data is back. 1.1.3 went out with it empty by accident, sorry!

## 1.1.3

- The share data script has a .bat now, so you can just double-click it (`tools/community/share-scrollkeeper-data.bat`). It also finds your WoW folder on its own, so it works no matter where the game is installed.
- When you share your data on GitHub, the issue gets closed automatically once your data is in a release, so you know it made it in.

## 1.1.2

- **First-time setup.** The first time you log in with Scrollkeeper a little setup window walks you through a few quick questions, one page at a time. On a mage: which panel view, minimap button and/or scroll icon, hide in combat, how much to share, and language. On other classes: tooltip lines, the mailbox helper, sharing and language. Run it again any time with `/sk setup`.
- **Minimap button** (finally lol). The usual round button on the minimap edge with your scroll count. Left-click opens the panel, right-click opens settings, drag it around the minimap. Don't want it? Turn it off in the settings.
- **Pick your language** in the settings (Auto, English, Deutsch, Español, Français). Needs a /reload to switch.
- The About page says where to find me in game (Archmage Naage, PvE) and thanks the people who helped. Thanks Curnil!
- New little scroll button on the panel's title bar (next to the book) that turns the scroll icon on and off. It's greyed out when the icon is off.
- The settings page isn't one giant list anymore. It's split into sections (Panel, Tooltips and chat, Sharing, Mailbox/guild bank/AH, Map), stuff that depends on something else greys out when it's off, and there's a "Move to middle" button if you lose the panel off screen.
- Fixed a bunch of German/Spanish/French text that was still showing in English on the panel.
- The About page says I'm Natop on CurseForge now too.
- Sharing your data is way easier now. Scrollkeeper keeps your latest export when you log out, so there's a little script (`tools/community/share-scrollkeeper-data.ps1`) that opens the GitHub "Share your data" page with everything already filled in. You just hit Create.

## 1.1.1

- **Scroll icon** (thanks Curnil for the idea!). Turn it on in the settings and you get a little icon you can put anywhere, with the number of scrolls you can decipher right now (green when some still give skill-ups, and it glows when Study is ready). Click it to open or close the panel in whatever view you picked, so you can keep Advanced but only see it when you want.

## 1.1.0

Big one for alts and guilds!

- **Mailbox helper.** At the mailbox there's a new list next to the mail window that shows who could use the scrolls you're carrying. Your own mages first, then guildies, friends and group members who run Scrollkeeper. Skill-ups are on top, then people who can at least read it. Click a name and it fills in the mail and attaches their scrolls (up to 7, click again after sending for the rest). It never sends anything, you still hit Send yourself. `/sk mail` shows the same list in chat.
- **Scroll swap board** (`/sk swap`, or click Scroll swap in Your Stats). Everyone running Scrollkeeper tells the network how many spare scrolls they have, any class. The board shows who has spares you'd level from, and which mages would level from yours. Click a name and it opens a whisper with a message ready to go.
- **Farming plan** (`/sk plan`, or hover Next goal in Your Stats). Tells you how many skill-ups to your next tier, about how many scrolls that is at your colors, how many scrolls you find an hour, so how long it'll take, and where the most scrolls drop.
- **Auction house prices.** Scrollkeeper saves mage scroll prices on its own now (not the regular ones like Scroll of Agility). Anything you look at gets saved, or hit the new Scan scrolls button (or `/sk scan`) to grab all of them at once. Prices show on scroll tooltips with how old they are.
- **Guild bank dots.** Scrolls in the guild bank get a little colored dot if you, one of your mages, or a guildie would get a skill-up from it. The number is how many people.
- **Chat notes.** When someone links a scroll in chat and asks who needs it, you get a little note (only you see it) saying if it's a skill-up for you or your mages, with an [I'll take it] button to answer.
- **Sheep backfires get logged now** lol. Every time Comprehend Scroll turns you into a sheep it gets counted, and it's shared so we can finally see how often it really happens.
- **Spanish, French and German!** Heads up though, these were translated with AI so there's gonna be mistakes. If you speak one of them and something reads weird, please send a fix on GitHub (the files are in the Locales folder), I'd really appreciate it.
- Sharing with everyone is on by default now. Odds, drop spots and libraries come from every Scrollkeeper user online, not just your guild and group. It's a hidden channel so it won't clutter your chat.
- Friends who aren't in your guild show up now too, as long as they run Scrollkeeper.
- `/sk export` now also carries the data you've heard from other Scrollkeeper users, so when you post a [Data] issue you're helping everyone you've run into get counted. No names, just their random export code so nobody gets counted twice.
- Your alts are saved with their full name now (first name and surname), so mail goes to the right character.
- Works better on non-English clients in general (Bundle of Scrolls and librarians get picked up in any language now).
- Fixed: the Imbue tooltip didn't say which weapon in your bags to swap to, and the "worth selling on the AH?" line for non-mages never showed up.
- You can turn all of the new stuff off in the settings if you don't want it.

## 1.0.0 – first real version

This is the first version I'd call done. It does pretty much everything I wanted for Comprehension:

- One window with Decipher, Study, Open bundle, Familiar and Imbue. All one click.
- Every scroll shows its skill-up color like professions do, and the Decipher button grabs the best one first.
- Your scrolls are sorted into Imbues, Familiars, Combat, Utility and Upgrades. The right imbue for the weapon you're holding gets a gold outline. If you click one you can't use yet it tells you why instead of wasting it.
- If you've got a weapon in your bags that fits one of your imbues, the Imbue button tells you to swap.
- Study timer for each of your mages, and it knows when you're standing by a librarian. Both libraries are on the map.
- Hand in a book to the librarian and Scrollkeeper learns it, and where books drop goes on the map.
- If other people in your guild or group run it, you all share what each scroll tier turns into, where scrolls drop, and who needs what. There's also data from other players built in so it's not empty on day one.
- Your alts know about your mages. Scroll tooltips on any character tell you which mage can use it.
- Scroll names are real item links everywhere, hover them or Shift-click to link them in chat.
- Hides in combat and comes back after (you can turn that off), and the X always closes it.
- Three sizes: Advanced, Simple, and Title only which is just the title and your skill bar.
- Works with Titan Panel / ElvUI data bars, the addon menu, Auctionator and TomTom.
- `/sk about` for links, `/sk bug` if something breaks, `/sk export` to share your data.

Everything before this (0.1 to 0.5.3) was testing.
