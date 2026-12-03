# V175 Bin Finder

Scan a part and the page shows, in very large type, where it goes or where it is:

- **Non-serialized parts** (scan the material #): the bin it goes in. Parts are grouped by equipment model, one model
  per bin, in **bins 1-40** (for example bin 1 = Lexmark MS725 / MS823); bins 41-50 are spare.
- **Serialized units** (scan the serial # or the tech ID, either one): where the unit is stored right now, from the
  serial file's `Location` column (for example `V175`, `V147`, `S048`). No bin.

Nothing prints and nothing is installed.

No inventory is stored in this repository. Each person loads their own SAP exports into the page,
and the files are read in the browser only. They are never uploaded. The page remembers them on that computer until
you load new ones or click **Forget files on this computer**.

## What's in the repo

| Path | What it is |
|---|---|
| `index.html` | The bin finder page |
| `layout/v175_bins.csv` | Which bin (1-50) each non-serialized material number goes in, plus maker / model / equipment group |
| `layout/v175_locations.csv` | What each bin holds |
| `layout/send_back.csv` | Material numbers that must be sent back instead of put away (`Material,Description,Reason`). Scanning one shows a red **SEND BACK** screen, even if the material isn't in the uploaded inventory or no files are loaded yet. `Reason` is optional and shown if filled in |
| `layout/v175_unit_parts.csv` | For each serialized material, which bin(s) hold parts for that equipment (`Material,PartsBins,Description`; several bins separated by `;`, blank = no parts bin) |

The page reads the two layout files from the same site, so open it from a web address (for example GitHub Pages),
not by double-clicking `index.html`.

## Files you load in the page (same columns as the SAP exports)

| File | Required columns |
|---|---|
| Inventory (e.g. `VanInventory.xlsx`) | `Material`, `Material Description`, `Unrestricted` |
| Serialized items (e.g. `7510.xlsx`) | `Serial Number`, `Material`, `Location`. Also used when present: `TechIdentNo.` (tech ID scans), `Equipment`, the second `Location` column, `Functional Loc.`, `Main WorkCtr`, `Stock Type`, `Description` |

`.xlsx` and `.csv` both work. Every row is used: there's no van or storage location to enter. The serial file can cover
the whole division, and any unit in it can be looked up.
The page tells you which file is which by its columns, so you can pick both at once or drag them onto the page.

## Using it

1. Open the page and load the two files once.
2. Click in the scan box (it stays selected) and scan, or type and press Enter.
3. A part's bin number fills the screen in blue. A serialized unit's stored location fills it in green. Red means the
   code isn't found, the part has no bin yet, or the unit has no location in the serial file. **Full screen** hides the browser's bars.

| Scan or type | Shows |
|---|---|
| `18000376` (material # of a part) | Its bin, the part, quantity on hand, and what else is in that bin |
| `3011357356507538` (serial #) | Where that unit is stored, the bin(s) holding parts for that equipment (tap one to list its parts), plus its material, tech ID, equipment #, work center and stock type |
| `101203635` (tech ID) | The same as scanning its serial # |

Serial #, tech ID and equipment # lookups must match exactly. A few near matches are still shown, but with a yellow
**Check this match** box and a yellow border, so you can confirm it's the right unit:

| Entered vs. what's on file | Result |
|---|---|
| Identical | Shown normally |
| Same characters, different upper/lower case | Shown, flagged yellow |
| Extra characters before or after the ID on file (e.g. a scanner prefix) | Shown, flagged yellow, with the matching part highlighted |
| A run of 5 or more characters that is part of a longer ID on file | Shown, flagged yellow. If several units match, they're listed to pick from |
| Anything else | **NOT FOUND** |

Exact material numbers are always checked before the near-match rules.
| `18011689` (material # of a serialized part) | Every unit of that material: a count per location and a list of units with their serial # and tech ID. Click a unit to show it on its own |
| `18000376\|1` | Reads the material # out of an older printed label |
| A 2D label holding the material #, `Bin:`, description and, on serialized items, `Tech:` and `Serial:` | Reads the **serial #** first, then the **tech ID**, and shows where that unit is stored. If neither is in the serial file, it shows the material # with a yellow note saying the label's serial / tech ID weren't found. Labels without a serial (`18010703` / `Bin:` / description) use the material #. After a label is read, the rest of it is ignored for 1.5 seconds so it never shows up as extra scans |
| `Serial:S17347010503410` or `Tech:100708560` | The `Serial:` / `Tech:` prefix is ignored |
| Words from a description, e.g. `lane 8000`, `fuser`, `usb-c cable` | Every word must appear (any order, any case) in a part's description, maker or model. One match opens it; several show a list with each part's bin (or how many serialized units there are). Tap a row to open it. Only used when the entry doesn't match a material #, serial #, tech ID or equipment #, so scans are unaffected |
| Unknown code | **NOT FOUND**, a beep, and the code is listed under **Unknown codes**. Type the material #, serial # or tech ID next to it and that code works from then on (saved in this browser) |

**Recent** under the display lists the last 10 parts scanned; click one to show it again.

## Moving a part or adding a new one

Edit `layout/v175_bins.csv` (`Material,Bin,Maker,Model,Group`). Parts in the inventory that aren't in this file
show as **NO BIN**, and the page counts them after you load your files.
