# Exfil

Tarkov task tracker with raid plans, maps, a key checklist, a hideout tracker and parties. Windows only. One file, nothing to install, no account.

## Start it

1. If you got a zip, right-click it and choose **Extract All**.
2. Double-click **Exfil.exe**. The first time, Windows may show a blue warning because the program isn't signed. Choose **More info**, then **Run anyway**.
3. Press **Turn on log sync**. Your active and finished tasks fill in by themselves.
4. For a desktop icon, right-click Exfil.exe and choose **Show more options**, **Send to**, **Desktop (create shortcut)**.

**Updates:** Exfil looks for a new version on its GitHub page when it starts and every 3 hours, and downloads it by itself. Press **Update ready, restart** at the top, or just open Exfil the next time. Your progress stays. To turn this off, put `update=off` in Exfil.cfg. You can still check by hand in Settings.

Coming from a version that opened in Edge and something is missing? Open Settings and press **Bring progress from Edge**.

## Change the port

Exfil uses port 17178 on your own PC. If another program needs that port, open **Exfil.cfg** (next to Exfil.exe) in Notepad, change the number after `port=`, save it and start Exfil again. Use a number from 1024 to 65535. Your progress moves with you, and friends in your party don't need the same port.

If Exfil.cfg is missing, Exfil makes a new one when it starts.

## Loot

The **Loot** tab ranks the best loot places on each map and marks them on the map. Click a place to zoom in and see what can spawn there and which key rooms are there. The colored buttons above the map show or hide valuable items, safes, weapons, tech, medical loot, hidden stashes and the rest. Hover over a dot to see what it is.

For loot runs without keys, choose **No key rooms**: locked rooms leave both the ranking and the map. **Rooms I have keys for** keeps the ones you can open, and you can tick your keys right there. The data doesn't say which loot is behind a door, so Exfil goes by how close it is to a locked door, and a few spots can be wrong.

Loot is random, so a spot can be empty. Positions and prices come from tarkov.dev. The ranking is Exfil's own: it adds up the item prices, plus an estimate for each type of container, where good loot lies close together.

## Items

Type an item in the **Items** tab to see whether to keep it or sell it. Exfil checks your unfinished tasks, your hideout and your keys, shows how many you still need, and compares the flea market with the traders. It also lists the crafts and barters the item is part of. Without a search, the list shows what to look out for in your next raids.

Prices come from tarkov.dev. The flea market price is the average of the last 24 hours, minus an estimated fee without hideout or skill discounts. Exfil can't see your stash, so type in how many you have.

## Ammo

The **Ammo** tab shows every round as a tier list or a table. **Against armor** ranks by penetration, **Against no armor** by damage. Choose a caliber, or show only what traders sell up to a level. The table also shows the chance to go through armor classes 3 to 6 and where you can get the round. The numbers come from tarkov.dev; the tiers and chances are Exfil's own estimates.

## Bosses

Pick a map to see its bosses in the raid plan: the chance per raid in your mode, where they appear, how many guards they have, and which of your tasks needs them. For the Goons it also shows the map where players last reported them. The numbers come from tarkov.dev, and Battlestate can change them for events. Click **Bosses** to fold the list away. The little faces are drawn for Exfil.

## Keys and hideout

- **Keys:** tick the keys you own. The list shows what your active tasks need, what later tasks need, and which of your keys no unfinished task needs. The raid plan has the same checkboxes.
- **Hideout:** click a level number to match your hideout in game. The list on the right adds up the items you still need. Type in what you have, and press **Mark level built** when you upgrade.
- **Game edition:** choose yours at the top of the Hideout tab. Left Behind starts with stash level 2, Prepare for Escape with 3, Edge of Darkness and The Unheard with 4. The Unheard also has the Cultist Circle.
- **Levels from screenshots:** turn on **Read station levels from my Tarkov screenshots**. In game, open a station in your hideout and press Tarkov's own screenshot key. Exfil reads the picture on your PC and shows the level it found. Check it, then press **Update**. You can also paste a picture with Ctrl+V or choose a file. It works with the game in English. Exfil never captures the screen itself. It stays off until you turn it on.
- Tarkov's logs don't contain your stash items, so you fill those in yourself.

## Play with friends

Nobody has to host a server. Everyone runs their own copy.

1. **You:** send the zip to your friend. They do the steps above.
2. **You:** open the **Party** tab, type your name, press **Create party**, then **Copy code**.
3. **You:** send the code to your friend in a private message.
4. **Friend:** open the **Party** tab, type a name, paste the code, press **Join**.
5. Both names turn up in the Party tab. From then on the party reconnects by itself whenever you both have Exfil open.

### Friend list

1. While you're in a party together, press **Add friend** on their card. They press **Accept**. You both need this version or newer.
2. From then on the Party tab shows when they're online. Press **Invite** and they get a question on their screen, or press **Ask to join** when they're in a party. No code needed.
3. **Friends can join my party without asking** lets them in by themselves, handy while you're in a raid. It's off until you turn it on. Everyone in the party then sees their progress and the other way round.
4. **Show friends when I'm online** hides you when you turn it off. You then can't see them either.

### Playing together

Tasks you share say **You and (friend) both have this**, come first on each map, and have a green ring on the map. The **Shared** button above the list shows only those. Open a task to see how far each of you is.

Someone missing? First check that everyone has the same version, code and mode. Then press **Reconnect** in the Party tab on the PC that sees nobody. If a network blocks two of you from connecting, a friend who can reach both passes your info along.

You need to be in the same mode (PvP, PvE or Season) to compare tasks. Up to 5 people.

**Not connecting?** Check that both codes match and that you both have the app open, then press **Sync now**. If Windows Firewall asks, allow Exfil and Microsoft Edge WebView2. Some mobile, school and work networks block direct connections. Use Radmin VPN for those:

### If a friend still can't connect: Radmin VPN

1. **Everyone:** install [Radmin VPN](https://www.radmin-vpn.com/) and join the same Radmin network (one of you creates it, the others join).
2. **Everyone:** open Exfil with the same party code. If Windows Firewall asks about Exfil, tick both boxes and allow it.
3. Exfil tries the normal connection first. After about 10 seconds it uses Radmin by itself, even if the party server can't be reached. The friend's card then says **through Radmin VPN**.

Hamachi and ZeroTier networks are used the same way. **Turn off** in the Party tab stops Exfil from using the VPN.

## Privacy and rules

- Exfil reads quest messages from Tarkov's text logs, only if you turn that on. It never touches the running game, its memory, network traffic or your screen.
- Party members get your name, mode, level, faction, task progress and whether you're online, in game or away, encrypted with the party code. You connect directly, so they can also see your IP address, and your VPN address if you use Radmin VPN, Hamachi or ZeroTier. On such a network Exfil listens on the VPN adapter while you're in a party. Others on that network can tell that Exfil is running, but can't read anything without the party code. Only share the code with people you trust.
- People on your friend list see your name, mode, level, how big your party is and whether you're online, in game or away, also when you're not in a party. Your PCs connect directly for that, encrypted with a key only the two of you have. Exporting your progress leaves out your friend list and party code.
- Task, map and hideout data: tarkov.dev. Guides and photos: Escape from Tarkov Wiki contributors. Not affiliated with Battlestate Games.

Exfil has its own window. Inside it uses WebView2, Microsoft's browser component that comes with Windows 11, so you'll see "Microsoft Edge WebView2" in Task Manager while Exfil is open. Your progress is saved in `%APPDATA%\Exfil\progress.json`. That file also holds your party code, so use Settings, Export progress if you want a copy to share.

Exfil.exe includes the Microsoft WebView2 library, Copyright (C) Microsoft Corporation, used under its license:

```
Copyright (C) Microsoft Corporation. All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

   * Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.
   * Redistributions in binary form must reproduce the above
copyright notice, this list of conditions and the following disclaimer
in the documentation and/or other materials provided with the
distribution.
   * The name of Microsoft Corporation, or the names of its contributors 
may not be used to endorse or promote products derived from this
software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
"AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```
