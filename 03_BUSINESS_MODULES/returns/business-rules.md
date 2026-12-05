# Returns — Business Rules
- Separate flows for sales returns vs purchase returns. **VERIFIED** by file names.
- Must reference original invoice/details. **PARTIALLY VERIFIED**.
- Sales return increases stock back / reverses COGS-revenue effects; purchase return decreases stock and reverses purchase effects. **VERIFIED** by accounting function names/logic intent.
- Permissions: `Return_`, `ReturnReport`, `Return_Report`. **VERIFIED**.
