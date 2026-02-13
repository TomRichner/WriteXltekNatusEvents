# WriteXltekNatusEvents

Write data clip markers to XLTEK/Natus EEG `.ent` files so clips can be exported via NeuroWorks.

## Motivation

XLTEK (Natus) is a common clinical EEG system. After a recording, a clinician or researcher may want to export specific time segments (clips) for offline analysis. Normally this is done manually in the NeuroWorks viewer. This tool automates it — a 3rd-party analysis in Python or MATLAB identifies segments of interest, and this tool writes the corresponding clip markers directly into the `.ent` file.

## Workflow

1. **Analyze** — Run seizure detection, artifact rejection, or any analysis on the XLTEK data (using [XltekNatusToMat](https://github.com/TomRichner/XltekNatusToMat) or similar)
2. **Mark** — This tool writes `ClipNote` records into a **copy** of the `.ent` file, each defining a start/end time
3. **Export** — Open the modified study in NeuroWorks, where the clips appear and can be exported

## Related Repos

| Repo | Role |
|------|------|
| [XltekNatusToMat](https://github.com/TomRichner/XltekNatusToMat) | Read XLTEK data and export to MATLAB `.mat` format |
| [xltek2mef](https://github.com/MayoNeurologyAI/xltek2mef) | Reference C code for understanding the XLTEK binary format |

## Implementation

See `detailed_plan.md` (not in repo) for the `.ent` file format spec, ClipNote record structure, and step-by-step plan.
