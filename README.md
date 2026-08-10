# Tiwana

Tally Prime / Tally.ERP 9 layi TDL customizations.

## Ledger Group XML Export

`ledger-group-xml-export.tdl` — Ledger Master nu group de hisaab naal XML vich export karo. Sirf selected group de ledgers export honge (jaise **Sundry Debtors**), saare nahi.

### Load karna

1. Tally kholo
2. **F12** > Product & Features > TDL & Add-on > **F4**: Manage Local TDL
3. **F3**: Select TDL > `ledger-group-xml-export.tdl` choose karo
4. Tally restart karo (je load on startup enabled hai)

### Use karna

1. **Gateway of Tally** > **Ledger Group XML Export** (key: **G**)
2. **Select Group** field vich group choose karo (default: Sundry Debtors)
3. Neeche sirf oh group de ledgers dikhenge (sub-groups vich de ledgers vi include)
4. XML export:
   - **Alt+X** — direct XML export button
   - **Alt+E** (Export) > Format: **XML (Data Interchange)** > Send

### Example

| Group select | Export hoga |
|---|---|
| Sundry Debtors | Sirf Sundry Debtors (te sub-groups) de ledgers |
| Sundry Creditors | Sirf Sundry Creditors de ledgers |
| Bank Accounts | Sirf Bank Accounts de ledgers |
