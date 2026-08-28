# Making Every Pixel Count

These are the files from my session **Making Every Pixel Count**, presented on **August 28th 2026** at the **Azerbaijan Data & AI Community**.
In this session I showed how to use Bookmarks, Field Parameters and Tooltips to add more information and context to your reports without overwhelming your users with too many pages or visuals crammed on one page. 

We looked at:
- bookmarks and bookmark navigators;
- field parameters;
- drillthroughs;
- tooltips using native visuals vs HTML Content.

I included both the **PBIX** and the full **PBIP** project. 

## Repository contents

```text
.
├── SzilagyiKarin_MakingEveryPixelCount.pbix
├── SzilagyiKarin_MakingEveryPixelCount.pbip
├── SzilagyiKarin_MakingEveryPixelCount.Report/
└── SzilagyiKarin_MakingEveryPixelCount.SemanticModel/
```

| Item | Purpose |
|---|---|
| `SzilagyiKarin_MakingEveryPixelCount.pbix` | The complete report packaged as a single Power BI Desktop file. This is the quickest option if you only want to open and explore the report. |
| `SzilagyiKarin_MakingEveryPixelCount.pbip` | The Power BI Project entry point to open the Project Version of the report where you can edit the definition files in the folders below and see the changes in Power BI. It points Power BI Desktop to the report folder. |
| `SzilagyiKarin_MakingEveryPixelCount.Report/` | The report definition: pages, visuals, bookmarks, report settings, themes, and static resources. |
| `SzilagyiKarin_MakingEveryPixelCount.SemanticModel/` | The semantic model definition: tables, measures, relationships, calculations, and data-source metadata. |

## Which version should you open?

### PBIX: explore the finished report

Open `SzilagyiKarin_MakingEveryPixelCount.pbix` if you want to follow the session examples in Power BI Desktop and interact with the finished report.

### PBIP: inspect the bookmark setup in code

Open the PBIP folder when you want to see what Power BI stores behind the UI. This is particularly useful for the bookmark examples: you can compare the bookmark JSON files, see exactly which visuals each bookmark controls, and inspect the saved filter and display states directly.

The PBIP is also the best place to study the **dynamic single-button switch** shown in the session. The relevant report JSON and model TMDL files are called out below so you do not have to search through the entire project.

The PBIX and PBIP are separate copies of the same report. Saving a change to one does not automatically update the other.

## PBIP structure in plain language

A PBIX stores the report and semantic model in one binary file. A Power BI Project instead saves them as a small entry-point file plus folders containing mostly human-readable text files.

```text
SzilagyiKarin_MakingEveryPixelCount.pbip
│
└── points to → SzilagyiKarin_MakingEveryPixelCount.Report/
                  │
                  ├── definition.pbir
                  │     └── references the semantic model by relative path
                  │
                  ├── definition/
                  │     ├── pages/
                  │     ├── bookmarks/
                  │     └── report-level settings
                  │
                  └── StaticResources/

SzilagyiKarin_MakingEveryPixelCount.SemanticModel/
├── definition.pbism
├── definition/
│   ├── model.tmdl
│   ├── relationships.tmdl
│   └── tables/*.tmdl
└── diagramLayout.json
```

The most important pieces are:

- **`.pbip`** — a lightweight pointer used to open the project in Power BI Desktop. It does not contain the complete report by itself.
- **`Report/definition.pbir`** — connects the report definition to its semantic model. In this project, it uses a relative path to the adjacent `SemanticModel` folder.
- **`Report/definition/`** — stores the enhanced Power BI report definition (PBIR). Pages, visuals, bookmarks, and related report objects are separated into JSON files, which makes changes easier to inspect in Git.
- **`SemanticModel/definition/`** — stores the model in Tabular Model Definition Language (TMDL), including tables, measures, partitions, and relationships.
- **`.pbi/` folders** — may contain local settings or cached data created by Power BI Desktop. Machine-specific files such as `localSettings.json` and `cache.abf` should normally be excluded from Git.

The folders are part of the project. Downloading only the `.pbip` file will not work because it relies on the adjacent `Report` and `SemanticModel` folders and their relative paths.


## How to open the report

### Option 1: Open the PBIX

1. Download or clone the repository.
2. Open `SzilagyiKarin_MakingEveryPixelCount.pbix` in Power BI Desktop.

### Option 2: Open the PBIP project

1. Clone the repository or download and extract the **entire** repository while keeping the folder structure unchanged.
2. Open `SzilagyiKarin_MakingEveryPixelCount.pbip` in Power BI Desktop.
3. If Power BI asks you to apply externally detected changes, review and apply them.
4. Refresh the model if needed.

You can also open `SzilagyiKarin_MakingEveryPixelCount.Report/definition.pbir` directly. Because it references the semantic model by relative path, Power BI Desktop opens the report together with the adjacent model.

> [!NOTE]
> Power BI Project (PBIP), enhanced report format (PBIR), and TMDL capabilities can depend on your Power BI Desktop version and preview-feature settings. Use a current version of Power BI Desktop. If the project does not open, check **File → Options and settings → Options → Preview features** for the relevant developer-mode options.


## How the dynamic single-button switch works

The example is on the **Bookmarks** page. The easiest place to start in the PBIP files is the button with the GUID `13dcbcad7cc25174ba9e`.

This button does not have a fixed label or a fixed bookmark destination. Its label is supplied by the `_Dynamic Bookmark Label` measure, while its destination is supplied by the `_Dynamic Bookmark Target` measure. Both measures read the current value from the hidden `Bookmark State` table.

The report starts with the donut visible. In that state, the button says **Hide visual** and points to the **Visual Hidden** bookmark. That bookmark hides the donut and changes the saved state to `Visual Hidden`. The measures are then recalculated: the same button now says **Show visual** and points back to the **Visual Visible** bookmark.

The basic loop is:

```text
Current state: Visual Visible
        ↓
Button says “Hide visual” and points to the Visual Hidden bookmark
        ↓ click
The bookmark hides the donut and saves state = Visual Hidden
        ↓
Button now says “Show visual” and points to the Visual Visible bookmark
        ↓ click
The bookmark shows the donut and saves state = Visual Visible
```

### Files to inspect

All paths below are relative to the repository root. Start with the first row and follow the references from there.

| Order | GUID | This is the… | File and what to look for |
|---:|---|---|---|
| **1 — start here** | `13dcbcad7cc25174ba9e` | **Dynamic action button** | `SzilagyiKarin_MakingEveryPixelCount.Report/definition/pages/71acdede3ba7bd1b1a04/visuals/13dcbcad7cc25174ba9e/visual.json` — the button text uses `_Dynamic Bookmark Label`, the bookmark action uses `_Dynamic Bookmark Target`, and the visual-level filter holds the current `Bookmark State[State]`. |
| 2 | — | **Two dynamic measures** | `SzilagyiKarin_MakingEveryPixelCount.SemanticModel/definition/tables/_Measures.tmdl` — search for `_Dynamic Bookmark Label` and `_Dynamic Bookmark Target`. |
| 3 | — | **Hidden state table** | `SzilagyiKarin_MakingEveryPixelCount.SemanticModel/definition/tables/Bookmark State.tmdl` — contains the two states `Visual Visible` and `Visual Hidden`. |
| 4 | `0856c11c8ec05e03cace` | **Visual Hidden bookmark** | `SzilagyiKarin_MakingEveryPixelCount.Report/definition/bookmarks/0856c11c8ec05e03cace.bookmark.json` — hides the donut and saves the state `Visual Hidden`. This is the button's destination while the donut is visible. |
| 5 | `5536d8a41a61d3becb66` | **Visual Visible bookmark** | `SzilagyiKarin_MakingEveryPixelCount.Report/definition/bookmarks/5536d8a41a61d3becb66.bookmark.json` — shows the donut and saves the state `Visual Visible`. This is the button's destination while the donut is hidden. |
| 6 | `2e98bf3e43c2cbd7a817` | **Donut chart** | `SzilagyiKarin_MakingEveryPixelCount.Report/definition/pages/71acdede3ba7bd1b1a04/visuals/2e98bf3e43c2cbd7a817/visual.json` — the visual being shown and hidden. |
| 7 | `3e60771db522b2b1eabf` | **Single Button bookmark group** | `SzilagyiKarin_MakingEveryPixelCount.Report/definition/bookmarks/bookmarks.json` — groups the two bookmark GUIDs together. |
| Reference | `71acdede3ba7bd1b1a04` | **Bookmarks page** | `SzilagyiKarin_MakingEveryPixelCount.Report/definition/pages/71acdede3ba7bd1b1a04/page.json` — maps the page GUID to the display name **Bookmarks**. |

### The code that enables the switch

The helper table provides the two possible states:

```DAX
DATATABLE(
    "State", STRING,
    {
        {"Visual Visible"},
        {"Visual Hidden"}
    }
)
```

`_Dynamic Bookmark Label` changes the text displayed on the button:

```DAX
SWITCH(
    SELECTEDVALUE('Bookmark State'[State], "Visual Visible"),
    "Visual Visible", "Hide visual",
    "Visual Hidden",  "Show visual",
    "Hide visual"
)
```

`_Dynamic Bookmark Target` returns the ID of the *opposite* bookmark:

```DAX
SWITCH(
    SELECTEDVALUE('Bookmark State'[State], "Visual Visible"),
    "Visual Visible", "0856c11c8ec05e03cace",
    "Visual Hidden",  "5536d8a41a61d3becb66",
    "0856c11c8ec05e03cace"
)
```

The action button connects those measures to two different properties in its `visual.json`:

```text
visual.objects.text[].properties.text
    → measure: _Dynamic Bookmark Label

visual.visualContainerObjects.visualLink[].properties.bookmark
    → measure: _Dynamic Bookmark Target
```

The important part is that both bookmarks include only the button (`13dcbcad7cc25174ba9e`) and the donut (`2e98bf3e43c2cbd7a817`) as target visuals. Each bookmark stores a different filter value on the button and a different display state for the donut. That saved filter changes the result of both measures, so the same button is ready to perform the reverse action after the bookmark has been applied.

## Further reading

- [Power BI Desktop projects (PBIP)](https://learn.microsoft.com/power-bi/developer/projects/projects-overview)
- [Power BI Desktop project report folder and PBIR](https://learn.microsoft.com/power-bi/developer/projects/projects-report)
- [Power BI Desktop project semantic model folder](https://learn.microsoft.com/power-bi/developer/projects/projects-dataset)

## Disclaimer

This material is shared for learning and demonstration purposes. Product behavior and preview features may change over time.
