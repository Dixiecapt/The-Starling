![The Starling](icon.png)

**Download:** [the latest release](https://github.com/Dixiecapt/The-Starling/releases/latest). Take `TheStarling-0.18.9-thunderstore.zip` for a mod manager, or `TheStarling-0.18.9.zip` to install by hand. The illustrated manual is there too, and inside both zips.

# The Starling

## by Dixiecapt

**A small, fast dispatch cutter for Sailwind.** Light, weatherly and built for speed: mail, papers, passengers and small cargo, quickly. She has her own model, inside and out, and more than fifty lines of choices in the shipyard. She can be a cutter with one mast or a two-masted brig.

*Version 0.18.9 (beta). Please report any bugs to Dixiecapt with your BepInEx log (`BepInEx\LogOutput.log`).*

## What you need
- **BepInEx 5**
- **Dinghies** by Pr0SkyNesis (1.0.11 or newer). She does not load without it: her working rig is copied from its cutter when the game starts.
- **Shipyard Expansion** by NANDbrew (0.13.1): very much advised. The game's own shipyard shows only 8 lines a page. Without Shipyard Expansion the rest of her choices are left out, the mast reinforcements among them.

Works with, not needed: **Tamarack Island & Dalkey Reef** (her home port), **AutoSails**, **Topsail Yards**, **Towable Boats** (her four dock cleats), **Dangerous Waters** (guns for her ports), **Water Push Restored**, **Hand Over Hand** (its rope coils hang from her racks), **Better Drag** by AugSphere (1.4.0 or newer).

**With Better Drag** that mod decides how she floats and how fast she runs, so her own settings *Water drag ahead* and *Top speed in knots* do nothing. She is slower in a strong wind and lies deeper with a heavy cargo than without it, as other ships do. If you wrote numbers of your own for her into that mod's `com.AugSphere.BetterDrag.shipdata.json`, take them out: they come before hers.

**ShipShape** by NANDbrew is no longer needed (0.18.0 did need it). With it you also see the wear on the outside of her hull.

**New Beginnings:** a new game's gear is stowed aboard, in her hold under the cargo hatch, once you leave the free starting shipyard. The hatch starts shut: click it to open it. To have the gear on the dock, turn off *Spawn items on boat* in New Beginnings.

## Where she is
- **With Tamarack Island & Dalkey Reef:** at the mooring poles at Tamarack Island.
- **Without it:** at Fort Aestrin, between two mooring posts of her own inside the west pier.
- Price: **70 gold**. Go aboard and look about first. Her notices hang in the ports.

## The ship
- About 20 m long, 6 m wide, 2 m deep in the water.
- Hold, captain's cabin with a chart desk, and a forepeak for stores or two hammocks. Doors, hatches and ladders work.
- **One mast:** gaff main and three headsails. A topmast, a t'gallant pole and mast reinforcements carry more sail.
- **Brig:** two masts with square sails, and staysails between them.
- Changing from one mast to two takes several lines in the shipyard: both masts, the brig's three stays, and the brig's own tops, gun ports and reinforcements.

## In the shipyard
- **Hull and paint:** six hull woods, coppered bottom, oiled or varnished outside and inside, seven finishes for the rooms, three ages of wear.
- **Bow:** two bowsprits, netting, dolphin striker, spritsail gear, boomkins, trailboards, five figureheads (a starling, Rosa, Aurora, Mermaid A, Mermaid B).
- **Masts:** fighting tops and scout tops, ratlines, chain slings for the lower yards, wind flag or long pennant.
- **Guns:** two, three or four ports a side, and two stern chaser ports.
- **On deck:** three railings, hammock and sail netting, hatch tarpaulins, skylight, a ship's bell in three places, a binnacle, a gilded nameboard, a rowboat with a cover.
- **Below:** hold shelves, cabinet lockers, wall shelves, floor locker, dry mail racks, bulkheads with doors, a cabin bunk, a bilge pump.

## How things work
- **Ratlines:** click them and you are on them. Forward climbs, back comes down, jump slides you to the deck. You cannot fall off. To go down from a top, click the ropes at the hole in its floor.
- **Rowboat:** fit "Rowboat on the deck" in the shipyard. Click the coil of rope on deck to lower her. Click it again to hoist her in: she must be empty and within 25 m. She has two oars, two mooring ropes and a small anchor.
- **Shipyard says "too many boats"?** It counts the rowboat too. Hoist her in before you reach the yard, or leave her outside it. If you hoist her in inside the yard it goes on counting her: lower her again, row her well clear, and leave her there.
- **Gun ports:** click the lid.
- **Bell:** it strikes the half hours by the game's clock. Click it to ring it.
- **Hatch tarpaulins:** click the ring by the hatch to batten down, and the canvas to cast it off.
- **Low places:** in the cabin and its doorways you stoop as a sailor does.

## Good to know
- **Look her over before you buy, but do not save while you stand on her.** A ship you have not bought is put back at her place when a game loads, and you may start in the water.
- **"Recover" brings back the boat you boarded last,** as the game does with any boat. If that was the rowboat, the Starling stays where she is.
- **If the rowboat sinks with things in her,** click the coil of rope to recover her, then save and load the game before you unload her.
- **Before you take Shipyard Expansion out,** take the mast reinforcements off her in a shipyard. Without it you cannot reach that line any more.
- **Guns** need Dangerous Waters. Without it the ports only open and shut.

## Her sounds
- **Below decks the sea is quieter:** a little with a hatch open, more with all of them shut.
- **She sounds like a real ship:** recordings made aboard the frigate HMS Rose play as her rigging works under sail, as her timbers work below, as you wind the anchor, and as a sail goes up. No other mod is needed for them.

## Settings (F1, with Configuration Manager)
- **The Starling:** rudder power, water drag, top speed, the fore ladder's pace, the ratline hold, whether her sails keep clear of each other, how often and how loudly the bell strikes, and how much you stoop.
- **The Starling sounds:** the water along her hull, the waves at her bow, the wheel's creak, rigging, timbers, windlass, and a sail being raised.

All of them change at once.

## Install
**Mod manager:** install the package. It fetches BepInEx and Dinghies.
**By hand:** put the folder `DispatchCutter` into `BepInEx\plugins`. It holds `DispatchCutter.dll`, `dispatch`, `rowboat` and `CREDITS.txt`; they must stay together.

**Keep a copy of your save from before you installed her.** Once a game has been saved with the Starling installed, that save needs her: it does not load if you take the mod out. If you ever do take her out, install **Save Cleaner** by NANDbrew first: it takes her out of the save, with everything aboard her. That is so even if you never bought her.

## Credits
Made by **Dixiecapt with the help of Claude (Anthropic's AI)**.

- **Aquilartz** - the Caelanor, of Old Chronian: windlass, catheads, anchor, mooring hooks and deadeyes, made to fit this smaller ship and used with permission. Old Chronian itself is not needed.
- **Pr0SkyNesis** - Dinghies, whose cutter lends her working rig and her rowboat's oars, and the guide to making boats for Sailwind.
- **Kur** - the Shipwright notes.
- **Giravolt** and the **Museu Maritim de Barcelona** - the figureheads Rosa ("Mascaró de proa dama de la rosa, MMB", 3D model by Galo Bertran, Burzon*Comenge) and Aurora ("Mascaró de proa Blanca Aurora, MMB"). CC BY 4.0. Changed by us.
- **3DKeneisha (TimidClover)** - "Free Mermaid", made into Mermaid A. CC BY 4.0. Changed by us.
- **limagic2005** - "Mermaid 25mm B1", made into Mermaid B. CC BY 4.0. Changed by us.
- **Royal Museums Greenwich** - the Admiralty plans of the Requin (1795), used to model her lines. The plans are not in this mod.
- **Raw Lion Workshop** - Sailwind. Sails, wheel handling, bilge pump and beds are the game's own.

The recordings of HMS Rose are from *King Collection: Watercraft*. **Sound effects by Pro Sound Effects.** They are licensed for use in this mod only: please do not take them out of it or pass them on.

Links and what was changed are in `CREDITS.txt`. Licence of the four figurehead models: https://creativecommons.org/licenses/by/4.0/