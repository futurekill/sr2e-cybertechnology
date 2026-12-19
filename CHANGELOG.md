# Changelog

## 0.3.2 — 2026-12-19

- Verified on Foundry v14 (14.369): every compendium entry loads there. Foundry v13 still works. No content
  changes.

## 0.3.1 — 2026-12-14

### Fixed
- **Spurs did the wrong damage.** Spur, Retractable Spur and Oral Spur did (Str+2)M or (Str+2)L; the core melee table
  (SRII p.101) prints spurs at **(Str)M**, and the oral spur is "treated as a cyberspur" (p.25). Also fixed on the
  Six Million Nuyen Street Samurai and the Cyberzombie. sr2e 0.183.1 corrects the copies already in a world.

## 0.3.0 — 2026-11-15

Requires sr2e 0.156.0 (citations).

### Added
- **Citations**: every catalog item (and vehicle) records the page it's printed on (`system.citation`), shown as a badge on its sheet (needs sr2e 0.156.0+). `npm run validate` now fails an entry without one.

## 0.2.0 — 2026-11-15

### Added
- The improved datajack carries its identity (Rigger 2 p.17: Perception dice while rigging) and the eye laser designator
  its identity for indirect fire (sr2e 0.154.0, Part 4b).

## 0.1.2 — 2026-10-22

### Changed
- **Requires sr2e 0.115.0**, which adds cybermancy (optional) and signed Essence.
- **The cybermantic Chrome Kings show their printed negative Essence** (Cyber Logician −4,
  Cyberzombie −2.25, Six Million Nuyen Street Samurai −7.6) instead of 0. Their
  biographies now say how the rest of cybermancy applies to them. Re-import them to update.
- The Invoked Memory Stimulator and Automatic-Medication notes point at the system's
  Cybermancy setting.

### Fixed
- Four items repeated their ruling in their notes (the Automatic-Medication System, Eye
  Dataport, Optical Scanning Datajack Emitter and Eye Laser Designator).

## 0.1.1 — 2026-10-22

### Changed
- **Requires sr2e 0.111.0**, which applies Cybertechnology's cyberlimb rules (pairs,
  averages, limb Essence and pricing) to this module's items.
- **The Chrome Kings' printed pairs are two limbs, one per side.** "Cyberarms
  (left/right …)" and "Cyberlegs (right/left …)" were one item each with no side; each is
  now a left and a right limb, so the system's pair and mismatch rules see them. Their
  printed stats are unchanged (NPC stats are authored). Re-import them to update.
- **Automatic-Medication System and its refill:** the ruling that the table row's
  stray "3P-CC" is the item's legality is now confirmed, and both items' notes say so.
  The values don't change.

## 0.1.0 — 2026-10-21

### Added — the Cybertechnology book (FASA 7119)
- **Every item in the Cybertechnology Table (book p.93–99)**, as this book's own
  versions: 243 items in six compendia (Headware, Matrix & Rigging, Bodyware,
  Cyberlimbs, Implant Weapons, Gear & Services). Items that other books also print
  ship here too, with this book's values, so you can choose which version to use.
  - Values come from the master table, read twice from the scan; the description
    pages add damage, ranges, levels and rules notes, with page cites.
  - Levelled items use the purchase dialog's rating (datajacks, SPUs, crypto circuits,
    filtration…); items whose bonuses change by level ship one per level (dermal sheath,
    move-by-wire, body plating, reaction enhancer). Limb enhancements ship as fixed
    variants (Strength +1 … +6) at the book's prices.
  - Implant weapons are two items: the cyberware (Essence and price) and a 0¥ weapon
    (eye/oral guns and darts, cyberguns, cyberarm taser, tool laser, CyberSquirt).
    Melee implants (hand blade, shock hand, oral spur and whip, foot anchor) attack on
    their own.
  - Consumables and services: BrightLight batteries and bulbs, spray bonder, sheath
    sealer, healing lotion, auto-medication refills, repair rates.
- **The Chrome Kings (p.86–92)**: six NPCs with their stats exactly as printed and
  their cyberware, bioware and gear embedded. Negative (cybermantic) Essence shows 0
  for now, with the printed value in the biography.
- **Art for everything:** an icon for every item (level variants share their family's)
  and a full-colour portrait for each Chrome King, painted from the book's illustration.
- **Rulings on four printed conflicts** (data/rulings.tsv): the optical scanning
  emitter uses its description-page cost; the eye laser designator ranges 4,000 m; eye
  dataport levels are built from the dataport; tactical computer levels 3–4 ship with
  their estimated Essence and a GM-set price.
