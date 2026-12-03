# Searching and filtering the overview

## What this is for

Narrow the full systems list down to the rows you need with filters — by name, code, level, type, place, responsible person, spare coverage, catalogue item, order and more. Filters turn "every system at the facility" into "the seven systems I need to look at today".

## Who can do this

👁️ All personas — anyone with `systems-view`.

See [Access & Responsibilities](User-Guide-Systems#access--responsibilities) for what these personas mean.

## Prerequisites

- You are on **Systems → Overview**.
- See [Key concepts](User-Guide-Systems#key-concepts) for terminology.

## Steps

1. **To jump to one system, use global search.** The *Global search...* field in the toolbar opens the app-wide search palette (also **⌘K / Ctrl+K**); it does not filter the table. Type part of a name or code and pick the result. See [Getting around](User-Guide-Getting-around).

   ![Global search palette opened from the Systems Overview toolbar](images/user-guide-systems-images-overview-search.png)

2. **Open *Filters*** (the filter button in the toolbar). A side sheet opens with the filter fields. All filters you fill in must match together.

   ![Filters sheet of the Systems Overview](images/user-guide-systems-images-overview-filter-sheet.png)

3. **Fill in the fields you need:**

   | Group | Fields |
   |---|---|
   | Hierarchy | **All subsystems for parent** — only systems beneath the chosen system |
   | System | **Name**, **System Code**, **System Level**, **System Type**, **Importance**, **Description** |
   | Spares | **Spare Parts Coverage** (min / max), **Critical SP Coverage** |
   | People and place | **Responsible Person**, **Location**, **Control System Zone** |
   | Physical item | **Item Usage**, **Condition Status**, **Eun**, **Serial Number**, **Item notes**, **Price** |
   | Catalogue | **Catalogue Name**, **Part Number**, **Description**, **Catalogue Category** |
   | Order | **Order Name**, **Order Number**, **Order Request Number**, **Order Contract Number** |

4. **Check the chips.** Each active filter shows as a chip above the table; remove one with its ×. **Clear filters** at the bottom of the sheet removes them all.

5. **Sort** by clicking a column header.

6. **Choose columns** in the column-visibility menu on the right of the toolbar. Hide what you don't need for the task at hand.

7. **Expand a row** by clicking its name (rows with subsystems only) to see its subsystems without leaving the table.

`[VIDEO PLACEHOLDER: 35s — type a partial name → open Filters → pick a System Level and a Control System Zone → close the sheet → remove the level chip → sort by Importance → hide three columns]`

## Tips & gotchas

- **Share the view.** Filters are kept in the page address, so you can bookmark or send the link.
- **Several values in one field** match any of them; different fields must all match.
- **Blank catalogue and order columns** mean the system has no physical item. Filter on those fields to find systems without hardware.
- **Triage spares** by combining *Spare Parts Coverage* with *Importance* to find important systems with too few spares.
- **Refresh** (circular arrow in the toolbar) reloads the list and any rows you have expanded, keeping your filters — use it to see other people's changes.

## Related

- [Exporting systems to CSV](User-Guide-Systems-Exporting-csv)
- [Opening a system from the overview](User-Guide-Systems-Opening-a-system)
- The same systems as a tree → see the [Systems Explorer](User-Guide-System-Hierarchy) module.
