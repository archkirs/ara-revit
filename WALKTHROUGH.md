# From a model check to a drawing change

[ARA overview](README.md) · [Roadmap](ROADMAP.md)

This is a worked example with invented data. It illustrates the proposed answers. It records no live Revit or ChatGPT run.

## 1 · Which doors have no Mark value?

The project contains these four doors. The architect has selected three of them.

| Reference | Instance Mark | Selected |
|---|---|---|
| Entry | D-01 | No |
| Office | (empty) | Yes |
| Store | D-03 | Yes |
| Studio | D-03 | Yes |

<details>
<summary>Show the project check</summary>

**One of four doors has an empty Mark.** Check the Office door. This check reads the instance parameter. Whether a tag is visible on a sheet is a separate question.

</details>

## 2 · Which selected doors share a Mark?

<details>
<summary>Show the selection check</summary>

**One duplicate group among three selected doors.** Store and Studio both carry D-03. Office has no mark. Check the office numbering standard before deciding whether either door needs a new value.

</details>

## 3 · What is the total length of the selected walls?

The selection has changed. It now contains three walls and a door.

| Reference | Kind | Length in mm |
|---|---|---:|
| North | Wall A | 3600 |
| East | Wall B | 4200 |
| South | Wall A | 2400 |
| Entry | Door | — |

<details>
<summary>Show the quantity check</summary>

| Wall type | Measured walls | Length |
|---|---:|---:|
| Wall A | 2 | 6.00 m |
| Wall B | 1 | 4.20 m |
| **Total** | **3** | **10.20 m** |

All three selected walls have measured lengths. One selected door was excluded. The result covers the selection only.

</details>

These three checks use Read Only access. A partial result should say which records are still unverified.

<a id="window"></a>

## 4 · Which drawing still shows the old height?

> Raise the sill of one window from 900 mm to 1,000 mm. Keep its 1,200 mm height and show me what will change before you apply anything.

<details>
<summary>Show the proposed change and verification steps</summary>

**One window, 100 mm higher.** The head moves from 2,100 mm to 2,200 mm above the same level. The proposed change affects one instance. The window type stays the same.

| Item after the proposed move | Value | Review |
|---|---:|---|
| Sill above level | 1,000 mm | Matches the request |
| Window height | 1,200 mm | Unchanged |
| Head in section | 2,200 mm | Matches the geometry |
| Typed elevation note | 2,100 mm | Still shows the old head height |

Check whether the note applies to this window alone or to several openings. A blanket text replacement could introduce an error elsewhere.

1. Confirm the target window and read back the current values before applying a reviewed change.
2. If another user edited it, stop and refresh the proposal.
3. After approval, measure the opening and check the relevant elevation, section, schedule and affected notes.
4. Inspect the revised sheet and PDF if those actions were requested and authorized. Repeating the same absolute target should leave the sill at 1,000 mm.

</details>

This example illustrates the intended review process. It does not run a command or change a model.
