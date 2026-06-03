explain the formulas you used to create thi report

12:16
<button type="button" data-cds="Button" class="cds-reset group/btn relative isolate inline-flex shrink-0 items-center justify-center gap-1.5 whitespace-nowrap select-none border-0 outline-none rounded h-control font-sans text-body font-medium [&amp;:disabled:not([aria-busy])]:opacity-50 disabled:pointer-events-none transition-shadow duration-fast focus-visible:shadow-focus text-primary aria-pressed:text-accent aspect-square w-control px-0  !text-muted hover:!text-primary" aria-label="Retry"><span aria-hidden="true" class="absolute -z-[1] rounded-[inherit] transition-colors duration-fast group-focus-visible/btn:shadow-[inset_0_0_0_1px_var(--cds-page-bg)] bg-transparent group-hover/btn:bg-fill-ghost-hover group-aria-expanded/btn:bg-fill-ghost-hover inset-0 group-aria-pressed/btn:bg-accent group-hover/btn:group-aria-pressed/btn:bg-accent cds-btn-squish "></span><span class="inline-flex items-center gap-1 "><span data-cds="Icon" aria-hidden="true"></span></span></button><button type="button" data-cds="Button" class="cds-reset group/btn relative isolate inline-flex shrink-0 items-center justify-center gap-1.5 whitespace-nowrap select-none border-0 outline-none rounded h-control font-sans text-body font-medium [&amp;:disabled:not([aria-busy])]:opacity-50 disabled:pointer-events-none transition-shadow duration-fast focus-visible:shadow-focus text-primary aria-pressed:text-accent aspect-square w-control px-0  !text-muted hover:!text-primary" aria-label="Edit"><span aria-hidden="true" class="absolute -z-[1] rounded-[inherit] transition-colors duration-fast group-focus-visible/btn:shadow-[inset_0_0_0_1px_var(--cds-page-bg)] bg-transparent group-hover/btn:bg-fill-ghost-hover group-aria-expanded/btn:bg-fill-ghost-hover inset-0 group-aria-pressed/btn:bg-accent group-hover/btn:group-aria-pressed/btn:bg-accent cds-btn-squish "></span><span class="inline-flex items-center gap-1 "><span data-cds="Icon" aria-hidden="true"></span></span></button>
<button type="button" data-cds="Button" class="cds-reset group/btn relative isolate inline-flex shrink-0 items-center justify-center gap-1.5 whitespace-nowrap select-none border-0 outline-none rounded h-control font-sans text-body font-medium [&amp;:disabled:not([aria-busy])]:opacity-50 disabled:pointer-events-none transition-shadow duration-fast focus-visible:shadow-focus text-primary aria-pressed:text-accent aspect-square w-control px-0  !text-muted hover:!text-primary" aria-label="Copy" data-testid="action-bar-copy"><span aria-hidden="true" class="absolute -z-[1] rounded-[inherit] transition-colors duration-fast group-focus-visible/btn:shadow-[inset_0_0_0_1px_var(--cds-page-bg)] bg-transparent group-hover/btn:bg-fill-ghost-hover group-aria-expanded/btn:bg-fill-ghost-hover inset-0 group-aria-pressed/btn:bg-accent group-hover/btn:group-aria-pressed/btn:bg-accent cds-btn-squish "></span><span class="inline-flex items-center gap-1 "><span class="relative"><span data-cds="Icon" class="transition-all opacity-100 scale-100" aria-hidden="true"></span><span data-cds="Icon" class="absolute inset-0 transition-all opacity-0 scale-50" aria-hidden="true"></span></span></span></button>

## Claude responded: No formulas were used — the audit was done entirely in Python using pandas and openpyxl.

No formulas were used — the audit was done entirely in Python using **pandas** and **openpyxl**. The logic is pure set mathematics:

**Set operations on the SPN names:**

- `should_risk = SPNs where AppReg column C == "Y"`
- `in_risk = SPNs actually listed in the SPN_Risk_Block sheet`

Then the four categories fall out as:

| Category | Logic |
| --- | --- |
| ✅ Correct | `should_risk AND in_risk` (intersection) |
| ❌ Missing | `should_risk MINUS in_risk` (in AppReg with Y, but absent from policy) |
| ⚠️ Remove | `NOT should_risk AND in_risk` (in policy, but no Y in AppReg) |
| 🔴 Investigate | `in_risk MINUS all AppReg names` (in policy, doesn't exist in AppReg at all) |

The same logic is repeated for `SPN_NonTLoc_Block` using column D, and again for the AIB-SPs cross-reference.

openpyxl was then used purely for formatting — writing the results into colour-coded cells. There are no Excel formulas in the file itself; all the counts and classifications were calculated in Python before being written as static values.

If you'd like, I can rebuild it with actual Excel formulas (COUNTIF, IFERROR, VLOOKUP etc.) so the workbook recalculates if you update the source data — just let me know.