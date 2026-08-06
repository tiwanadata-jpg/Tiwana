# Tiwana TDL

Tally TDL project — field jo table/collection ton data laanda hai, par jad table khali hove taan manual entry ho sake.

## Problem

Ik field table ton data collect kar reha hai, par kade table vich koi data nahi hunda. Us case vich user field vich apni marzi naal likhna chaunda hai.

## Solution (TDL)

Apne field definition vich **2 attributes** add karo:

```tdl
[Field: Tiwana Entry Category]
Use       : Name Field
Table     : Tiwana Category List, TiwanaCategoryName
Show Table: On Empty
Dynamic   : ""
Storage   : TiwanaEntryCategory
```

| Attribute | Kaam |
|-----------|------|
| `Table` | Collection/table ton dropdown list |
| `Dynamic : ""` | Jo value table vich nahi, oh vi accept (manual entry) |
| `Show Table : On Empty` | Table khali hove taan field blank reh ke manual likh sakde ho |

## Files

| File | Description |
|------|-------------|
| `tiwana.tdl` | Poora sample — Category Master + Data Entry form |
| `tiwana-field-patch.tdl` | Sirf apne existing field vich lagana wala pattern |
| `sale-quality-fix.tdl` | SaleQualty1 fix — collection create + field |
| `aggregate-udf-cursor-fix.tdl` | Aggregate UDF (4 fields) — save te cursor jump fix |
| `sale-party-aggregate-fix.tdl` | **SalePartyDetail1** fix — `Break After: #SaleQty1` → akhri field |

## Aggregate UDF — Save te cursor pehli field vich jump

Jad aggregate UDF vich 4 fields han te kisi duji field ton form save karo, cursor pehli field vich chala janda hai.

**3 main fixes:**

1. **Break On** — pehli field (`$$Value`) di jagah **akhri field** te lagao:
   ```tdl
   Break On : $$IsEmpty:$TiwanaAggRate
   ```
2. **Part ton `Set Always : Yes` hatao** — sirf table+manual field te lagao
3. **`Invisible` / `Option` / `Switch` di jagah `Inactive` lagao** — form repaint nahi hundi

Poora sample: `aggregate-udf-cursor-fix.tdl` — **Tiwana Agg UDF Sample** menu vich.

## SaleQualty1 — QualitytypeName collection nahi hai

`QualitytypeName` field/storage da naam hai, collection da nahi. `Table` attribute vich **pehla collection** chahida:

```tdl
Table : Quality Type List, QualityTypeName
;;      ^^^^^^^^^^^^^^^^  ^^^^^^^^^^^^^^^^
;;      [Collection: ...]  field in collection
```

Poora code `sale-quality-fix.tdl` vich hai — 3 options:
1. **Master + Collection** banao (recommended)
2. **Sirf manual** — Table hata do
3. **Purani vouchers** ton auto list

## Tally vich Load Karna

1. Tally kholo
2. **F12** → **Product & Features** → **Manage Local TDL**
3. **F4: Manage Local TDL Files** → path select karo jithay `tiwana.tdl` hai
4. Tally restart karo
5. Gateway menu vich **Tiwana** dikhega

## Test Karna

1. **Tiwana → Data Entry** kholo
2. Category table **khali** hove → field vich direct manual likho (e.g. "Wheat")
3. **Tiwana → Category Master** vich categories add karo
4. Dubara **Data Entry** kholo → dropdown suggestions aayengi
5. Dropdown ton select **ya** nawa naam manual likh sakde ho — dono kaam karenge

## Apne Existing TDL vich Lagana

`tiwana-field-patch.tdl` dekho. Sirf apne field vich add karo:

```tdl
Show Table : On Empty
Dynamic    : ""
```
