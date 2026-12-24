![Player claiming a daily reward around the city with confetti](UPLOAD:00-thumbnail.gif)

Instead of rewarding players just for logging in and disconnecting, **Cortex Daily** pays people who actually play. Fifteen minutes in the city unlocks today's reward on a 30-day calendar that repeats all year, and one key claims it right on screen with no menu to open.

**Download:** [Cortex Daily on gsdmods.com](https://gsdmods.com/scripts/cortex-daily?utm_source=cfx.re&utm_medium=social&utm_campaign=cortex-daily-year-round&utm_content=buy-top) · [GitHub release](https://github.com/IEver3st/cortex-daily/releases/latest)

### Waits until the player is not busy

![Car driving and stopping before the reward coins rise and get claimed](UPLOAD:01-drive.gif)

Nothing pops up while a player is speeding down the road, fighting, dead, inside a menu, or watching a cutscene. Once the car slows down or the scene settles, a short row of coins rises at the bottom of the screen with today's reward in the middle. One key flips the coin with confetti, and if they ignore it the coins slide away and come back later.

### 30-day calendar in /daily

![Browsing the /daily 30-day calendar with arrow keys](UPLOAD:02-calendar.gif)

Typing `/daily` opens the whole 30-day month so players can browse every reward with the arrow keys or d-pad. Coins show the item, weapon, and cash pictures straight from your inventory, while claimed days keep their art under a check badge along a filled progress path. The side panel highlights the selected day, any bonus track extras, and how many days remain until the next big payout.

### Mystery rewards on day 14

![Day 14 question mark coin flipping to reveal a prize at the observatory](UPLOAD:03-mystery.gif)

Mystery days show up as a question mark until the moment they are claimed. Press the claim key and the coin flips over to reveal what you won.

### Keep your spot if you miss a day

![Claiming the day 30 month bonus outside a Vinewood theatre](UPLOAD:04-month.gif)

Missing a day does not send you back to day 1, and an earned day you forgot to claim pays out automatically with your next one. Finishing day 30 pays the month bonus and rolls the calendar right back to day 1.

[Get Cortex Daily free](https://gsdmods.com/scripts/cortex-daily?utm_source=cfx.re&utm_medium=social&utm_campaign=cortex-daily-year-round&utm_content=buy-mid)

### For server owners

- Active playtime is tracked on the server (15 minutes by default). Players who stand still or ride as a passenger for 10 minutes stop counting toward the day, or you can set it to 0 for join rewards.
- Build cycles from 7 to 31 days using cash, bank money, inventory items, weapons, mystery crates, or your own custom scripts and events.
- Add bonus tracks for supporters, jobs, gangs, or anyone redeeming `/dailycode`, all paid in the same claim.
- Switch to dated events in `config/server.lua` whenever you want a limited run with its own rewards; a finished 21-day Winter Run sits in the config as an example to copy.
- Check progress, adjust minutes, jump days, grant tracks, or manage codes from console or in game with `/dailyadmin`.

### Installation and requirements

Qbox with ox_inventory and standalone are tested in game. Bridges for QBCore, ESX, and ox_core are included in `server/bridge/` but untested, so let us know if anything behaves unexpectedly. All player-facing text lives in `locales/en.json`.

1. Install [cortex-lib](https://gsdmods.com/scripts/cortex-lib?utm_source=cfx.re&utm_medium=social&utm_campaign=cortex-daily-year-round&utm_content=lib) 4.1.0 or newer (free).
2. Add `ensure cortex-daily` after `cortex-lib`, your framework, your inventory, and `oxmysql`.
3. Customize your rewards in `config/rewards.lua`.

Tables create and migrate themselves on startup. Without `oxmysql`, Daily stores progress in server KVP instead.

**Performance** (client resmon)

| State | Client time per frame |
| --- | --- |
| Hidden | 0.00 ms |
| Calendar open | 0.04 ms |

**Download:** [Cortex Daily](https://gsdmods.com/scripts/cortex-daily?utm_source=cfx.re&utm_medium=social&utm_campaign=cortex-daily-year-round&utm_content=buy-bottom) · [Docs](https://gsdmods.com/docs?utm_source=cfx.re&utm_medium=social&utm_campaign=cortex-daily-year-round&utm_content=docs) · [Discord](https://discord.gg/gsdmods)

---

**More from Cortex**

<table>
    <thead>
        <tr>
            <th><a href="https://forum.cfx.re/t/spawn-selector-for-qbox-preview-6-locations-at-street-level-and-walk-straight-in/5444303">Spawn Selector for Qbox</a></th>
            <th><a href="https://forum.cfx.re/t/remote-police-vehicle-spotlights-2-articulated-heads-look-to-aim-car-tracking-qr-remote/5442703">Remote Police Vehicle Spotlights</a></th>
            <th><a href="https://forum.cfx.re/t/rebuilt-3d-atms-4-retail-banks-physical-cards-credit-scores-loans-vaults/5441055">Rebuilt 3D ATMs & 4 Retail Banks</a></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="https://forum.cfx.re/t/spawn-selector-for-qbox-preview-6-locations-at-street-level-and-walk-straight-in/5444303"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/c/3/5/f/c35f45683d5407b6a49b886a03d39e14ee5e4298.webp"></img></a></td>
            <td><a href="https://forum.cfx.re/t/remote-police-vehicle-spotlights-2-articulated-heads-look-to-aim-car-tracking-qr-remote/5442703"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/f/6/6/e/f66e3822164c899508e89f668caf432eea718c19.gif"></img></a></td>
            <td><a href="https://forum.cfx.re/t/rebuilt-3d-atms-4-retail-banks-physical-cards-credit-scores-loans-vaults/5441055"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/b/6/7/f/b67f3bc8defeaac506bb8409486fb1d52b277a21.gif"></img></a></td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th><a href="https://forum.cfx.re/t/player-owned-vending-machines-105-3d-products-200-map-sites-stock-by-hand/5440648">Player-Owned Vending Machines</a></th>
            <th><a href="https://forum.cfx.re/t/live-whiteboards-everyone-draws-on-28-models-shapes-charts-city-map-break-repair/5440239">Live Whiteboards Everyone Draws On</a></th>
            <th><a href="https://forum.cfx.re/t/cortex-caseboard-red-string-investigation-boards-18-card-types-real-map-cards/5438647">Detective Evidence Board</a></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="https://forum.cfx.re/t/player-owned-vending-machines-105-3d-products-200-map-sites-stock-by-hand/5440648"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/8/7/9/1/8791baed98ce8dfbe1b3dec318aa713d91bdfc29.gif"></img></a></td>
            <td><a href="https://forum.cfx.re/t/live-whiteboards-everyone-draws-on-28-models-shapes-charts-city-map-break-repair/5440239"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/a/2/4/e/a24e0580bd480db8d3e665e6d01f19149b05819b.gif"></img></a></td>
            <td><a href="https://forum.cfx.re/t/cortex-caseboard-red-string-investigation-boards-18-card-types-real-map-cards/5438647"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/e/d/d/5/edd50d835655d475e03ea944bf7cccad9fc37665.webp"></img></a></td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th><a href="https://forum.cfx.re/t/cortex-polcam-police-helicopter-camera-target-lock-30x-zoom-thermal-night-vision/5438630">Police Helicopter Camera</a></th>
            <th><a href="https://forum.cfx.re/t/paid-cortex-flashlight-2-1-0-qbox-standalone-handheld-torches-uv-forensics/5434886">Flashlights and UV Forensics</a></th>
            <th><a href="https://forum.cfx.re/t/free-3d-gunsmith-for-fivem-save-and-share-looks-preview-in-spotlight-and-take-photos/5439798">Weapon Attachments in 3D (free)</a></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="https://forum.cfx.re/t/cortex-polcam-police-helicopter-camera-target-lock-30x-zoom-thermal-night-vision/5438630"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/6/7/4/d/674df4dfd9d16751038304de1b2307bcb72501b6.webp"></img></a></td>
            <td><a href="https://forum.cfx.re/t/paid-cortex-flashlight-2-1-0-qbox-standalone-handheld-torches-uv-forensics/5434886"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/3/f/5/a/3f5a5f2462fa1922a2543a983677f154b0ebd947.gif"></img></a></td>
            <td><a href="https://forum.cfx.re/t/free-3d-gunsmith-for-fivem-save-and-share-looks-preview-in-spotlight-and-take-photos/5439798"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/7/1/3/3/7133ec9e3e35047a5142e68afe85063a5de5e9b1.gif"></img></a></td>
        </tr>
    </tbody>
    <thead>
        <tr>
            <th><a href="https://forum.cfx.re/t/free-cortex-echo-see-the-gunshots-sirens-and-footsteps-your-deaf-players-cant-hear/5439409">Sound Marks for Deaf Players (free)</a></th>
            <th><a href="https://forum.cfx.re/t/free-cortex-thrusters-drive-up-walls-hover-boost-and-flip-any-car/5437348">Car Thrusters (free)</a></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><a href="https://forum.cfx.re/t/free-cortex-echo-see-the-gunshots-sirens-and-footsteps-your-deaf-players-cant-hear/5439409"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/2/1/6/3/216305d100f0117f25502cb35488c50c58ec5751.webp"></img></a></td>
            <td><a href="https://forum.cfx.re/t/free-cortex-thrusters-drive-up-walls-hover-boost-and-flip-any-car/5437348"><img width=225 height=127 src="https://forum-cfx-re.akamaized.net/original/5X/2/6/4/6/2646a7aa1aa48ad3f9a070b43e20f7782db9f113.webp"></img></a></td>
        </tr>
    </tbody>
</table>

---

| | |
| --- | --- |
| Code is accessible | Yes, the GitHub release includes readable source. |
| Subscription-based | No |
| Lines (approximately) | 5,130 Lua lines |
| Requirements | OneSync and `cortex-lib` 4.1.0+. Optional `oxmysql`. |
| Support | Yes, [Discord](https://discord.gg/gsdmods) |
