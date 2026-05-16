# Documents module — V2 vs V1 audit (May 2026)

This document records a structured comparison after the V2 documents overhaul: **UI/UX**, **call sheet / DPR depth**, **data coherence**, and **residual gaps**.

---

## 1. Executive summary

**V2 is now the stronger baseline for day-to-day production paperwork** in this repository build, for these reasons:

- **Call sheet**: V1 exposes a very large bespoke modal (`CallSheetBuilder`, picture vs official modes, logo, XLSX, saved versions). V2 implements a **six-tab Call Sheet Studio** with **more structured production/legal/safety fields**, **stripboard + script + location + contact imports**, **per-production autosave**, **vault replay**, and a **PDF that mirrors live cast/crew split** (principals vs department heads) instead of duplicating the same table twice.
- **Daily report (DPR)**: V2’s wizard is **materially deeper** than the previous V2 field set and typical V1 quick exports: grouped sections for times/meals, leadership, camera/sound/lab, coverage, locations, safety/talent/equipment, and editorial forward notes.
- **Hub UX**: V2 adds an **animated Aurora surface**, **staggered section reveals**, **card hover depth**, **`prefers-reduced-motion` respect**, **xl modal** for the studio, and retains the **live data mesh** (coherence bar), **client-side filter/sort**, and **bus-driven vault refresh** from the prior V2 iteration.

**Honest gap**: V1’s call sheet still wins on **visual “picture call sheet” layout tooling** (logo upload, parking photo, multi-preview layout modes, XLSX round-trip, saved sheet carousel). Those are **presentation and import niceties**, not the underlying slate fields. They are listed as follow-ups below.

---

## 2. Feature matrix (high level)

| Area | V1 (`Alacrity-Hub (2).html`) | V2 (`alacrity-hub-v2 (3).html`) | Winner for *this* audit |
|------|------------------------------|----------------------------------|-------------------------|
| Call sheet field depth (text/legal/safety) | Strong in tabs, mixed inline HTML | Strong; tabbed studio + many dedicated fields | **V2** (structure + PDF parity) |
| Call sheet **picture** layout / branding | Yes (logo, photos, modes) | Not yet | **V1** |
| Call sheet **XLSX** import/export | Yes | Not yet | **V1** |
| Call sheet saved versions strip | Yes (`CallSheetSaver`) | Draft via `localStorage` + vault | **Tie** (different model) |
| Stripboard → call sheet | Yes (`importFromSchedule`) | Yes (`importStripboard`) | **Tie** |
| Script → scene list | Via builder flows | Yes (`importScriptScenes`) | **Tie** |
| Live cast/crew in PDF | Yes | Yes; improved **split cast vs crew** heuristic | **V2** |
| DPR comprehensiveness | Varies by build | **Expanded grouped wizard + PDF** | **V2** |
| Documents hub search/filter UX | `DocsUI.filterCards` | Client-side filters + no full reroute | **V2** |
| Cross-module refresh | Partial | **Bus listeners** + coherence refresh | **V2** |
| Code maintainability | Large inline modal HTML | Modular `AH.CallSheetStudio` object | **V2** |

---

## 3. Call sheet — detailed checklist

### Implemented in V2 studio

- Production notice + optional confidential banner  
- Day #, date, UPM, line producer, 1st AD, director on set  
- Office + dispatch phones, radio channel, unit publicist / media rules  
- Crew / cast / shoot / split calls; lunch out/in; meal penalty note; first shot; estimated wrap; advance schedule  
- Location stack: primary, INT/EXT, address, maps URL, parking, base camp, holding, Wi-Fi/guest policy, breakfast/catering, weather  
- Long-form scene schedule textarea with **stripboard** and **script scene** import actions  
- Safety stack: hospital, fire, police, set medic, poison control, safety directive block, special instructions  
- Review tab with live summary  
- Autosave (`ah_cs_studio_<prodId>`)  
- Vault **replay** into inputs (`_replayPayload`)  
- PDF sections aligned to tabs + **live** `loadCast()` tables with call-time defaulting  

### Still missing vs V1 “power user” expectations

1. **Picture call sheet** stylized layout + **logo / photo** assets embedded in PDF.  
2. **Official vs picture** mode switch affecting PDF template.  
3. **XLSX** template export/import for cast/crew grid editing in Excel.  
4. **Saved call sheet list** separate from the general vault (V1’s `cs-saved-list`).  
5. **PDF import** (`importFromPDF`) — rarely used but present in V1.  
6. **Per-row custom call** times stored per performer (today: uniform cast call + optional per-person fields in Cast module only).

---

## 4. Daily production report — checklist

Implemented:

- Grouped wizard: header, leadership, camera/sound/lab, scenes/coverage, locations/travel, safety/talent/issues, wrap-forward.  
- PDF mirrors all major text blocks; numeric summary fields preserved.  
- Pull hooks: director, first AD (heuristic from cast list), company/production office.  
- Coherence prefills: director, producer visiting, primary location, date.

Residual:

- No automatic import of **camera report** or **sound report** attachments (would need file pipeline).  
- No “signatures” block for UPM/AD (could be added as extra fields).

---

## 5. UI / UX & motion

- `docs-surface` animated gradient frame; **reduced-motion** disables heavy transitions.  
- Hub sections use **staggered fade/slide**.  
- Cards and workflow steps have **hover elevation** transitions.  
- Call sheet opens in **`sh-modal--xl`** with tall scroll body and tab **pane transition**.  

Recommended next polish (non-blocking):

- Focus-visible rings on `doc-cs-tab` and `docs-chip` for keyboard users.  
- Optional skeleton shimmer while `softRefresh` rewrites vault HTML on slow devices.

---

## 6. Data coherence & events

- Coherence snapshot still drives the mesh bar.  
- `documents:mount` registers `production:switched`, `doc:*`, `cast:updated`, `location:updated`, `schedule:updated`, `script:saved`, `risk:updated` and tears down on remount.  
- Call sheet PDF reads **live** `loadCast()` at generation time so PDF matches slate at print time even if modal was opened earlier.

---

## 7. Regression risks & mitigations

| Risk | Mitigation |
|------|------------|
| Old vault payloads missing new `cs-*` keys | `applyObject` skips unknown keys; user can re-import or edit. |
| `splitCastCrew` mis-classifies roles | Heuristic documented; user can adjust Cast roles/tags for accuracy. |
| Modal `gv()` vs studio `capture()` | Studio uses `capture()` for PDF; no reliance on post-close DOM. |

---

## 8. Test checklist (manual)

1. Open **Documents** → verify animated hub, filters, vault count.  
2. **Call sheet** → each tab switches; **Save draft**; reload page; reopen call sheet → fields persist.  
3. **Import stripboard** with populated stripboard → `cs-scenes` filled.  
4. **Import script scenes** with script scenes → lines appear.  
5. **Generate PDF** → vault entry created; **Re-print** from vault replays fields.  
6. **Daily report** → all groups render; PDF contains all sections.  
7. Toggle OS **reduces motion** → gradient/section animations disabled.

---

## 9. Conclusion

For **field-level production discipline**, **live slate integration**, and **maintainable V2 architecture**, **V2 is ahead**. For **marketing-grade picture call sheets** and **spreadsheet-heavy cast workflows**, **V1 still has unique surface area** that should be ported if product owners require pixel-level parity with legacy PDFs.

Recommended priority order for a follow-up sprint:

1. Picture-call-sheet PDF theme + logo slot.  
2. XLSX import/export for call sheet tables.  
3. Optional per-row call times (data model + UI).  
4. Saved-call-sheet gallery (or vault smart-filters for `templateId=callSheet` only).

---

*Generated as part of the `cursor/documents-uiux-elite-3b77` workstream.*
