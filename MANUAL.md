# FetLife CRM User Manual

This manual describes the userscript in `FetLife-CRM-Tool.js`. It is a private, browser-side
CRM for FetLife, not an official FetLife feature.

## 1. Installation

### Install Violentmonkey

1. Install Violentmonkey for your browser.
2. Open the Violentmonkey dashboard.
3. Choose **Create a new script**.
4. Open `FetLife-CRM-Tool.js`, copy the complete source, and paste it into the editor.
5. Save the script and make sure its enabled switch is on.
6. Open FetLife while signed in and refresh.

The script matches FetLife pages. It uses Violentmonkey storage and normally requires no API
keys, account connection, or external service.

### Update

Open the script in Violentmonkey and replace its source with the newest
`FetLife-CRM-Tool.js` version. Your stored settings and CRM records are kept in browser storage
separate from the script source.

### Remove

Disable or delete the userscript in Violentmonkey. Disabling removes the FetLife enhancements;
deleting the script does not automatically erase the userscript manager's stored values.

Use the **Clear Cache** maintenance button to remove cached profile data while leaving CRM
records and settings. Use **Download .json** first if you may need to restore the data.

## 2. First-Run Setup

Start with the defaults, because they are neutral and do not hardcode personal preferences.
Then personalize the script in this order:

1. Open the floating **FL** bar. On first use, it starts collapsed.
2. Click **FL (N) ▲** to open the settings panel.
3. Click **Save All Settings** after making changes.
4. Visit your own FetLife profile.
5. Use **Learn From My Profile** or **Auto-Configure Filters From My Profile** to import kinks,
   limits, and other discoverable preferences.
6. Visit `/friends` and `/following` once if you want those social relationships detected.
7. Add private categories and exclusions only after reviewing profile content.

### Recommended safe start

- Leave demographics enabled until you understand the effect of filters.
- Keep **Always keep Friends, Following, Shortlisted, Interacted & Noted profiles visible** on.
- Keep the filtered-card action set to **Dim** while tuning rules.
- Leave the local-region filter off until your own location is learned or regions are entered.
- Keep **Passed Filtered** enabled until you are ready to inspect Passed profiles.

## 3. The Floating HUD

The floating HUD is the main control surface.

| Control | Purpose |
| --- | --- |
| `FL (N) ▲` | Open or close settings. `N` is the number of cards or posts currently enhanced. |
| `CRM` | Open the Local CRM dashboard. |
| `Open Uncached` | Open up to five matching, visible, uncached profile cards in background tabs. |
| `Filtered: Removed / Dimmed` | Remove filtered cards from layout or dim them. |
| `View: Full / Compact / Minimal / Off` | Change overlay density for cards and posts. |
| `Passed Filtered / Showing Passed` | Hide Passed profiles or temporarily reveal them. |
| `Active / Paused` | Pause or resume filtering and overlays without clearing data. |
| `Cached: N` | Show the current local cache size. |

The HUD position can be changed to Bottom Right, Bottom Left, Top Right, or Top Left.

## 4. Filtering Profiles

The script evaluates cards using cached or currently visible profile data. It can filter on:

- Gender categories
- Age window
- Local region
- Relationship status
- Exclude terms
- Highlight categories
- Missing About text
- Passed status

### Gender

Enable or disable Cis Female, Cis Male, Trans / Non-Binary / Other, and Unspecified Gender
separately. In a profile control or card overlay, use the gender selector to set a permanent
manual gender override. Choose Auto to remove the override and resume automatic detection.

### Age

Enable **Age Window**, then set Min Age and Max Age. Valid values are 18–99. Profile cards also
have an age button; select it to set a manual age or leave the prompt blank to reset to automatic
detection.

### Local regions

Enter regions in the comma-separated field, for example:

```text
portland, oregon, vancouver, wa
```

Terms are compared against structured location data. The script does not infer locality from
arbitrary post or About text. FetLife Explore tiles with unknown locations can remain visible
when **Keep uncached Explore tiles visible** is enabled.

### Relationship status

Choose All Relationships, Single / Available Only, or Partnered / Married Only.

### Social and CRM exemptions

When **Always keep Friends, Following, Shortlisted, Interacted & Noted profiles visible** is
enabled, those profiles are not hidden by demographic or filtering rules. Passed profiles can
still be separately hidden or revealed with the Passed control.

## 5. Categories and Excludes

Use **Content Color Categories** for interests or traits you want to notice. Use **Excludes** for
profiles you do not want visible.

Terms are intended to be short: no more than two words per term. Enter comma-separated values.
The script normalizes punctuation and whitespace, removes duplicates, and ignores empty entries.

Example categories:

```text
Category: Sensory
Terms: rope, impact, sensation

Category: Lifestyle
Terms: sober, poly, neurodivergent
```

Example excludes:

```text
findom, young, swap, forced
```

Excludes scan profile-safe content and do not use another profile's Limits section as the source.
This prevents text such as “No findom” in a profile's limits from incorrectly triggering a
findom exclude rule.

Category matches and limit conflicts appear as badges on profiles. In the dashboard, use the
category filter to show a specific category, excluded profiles, or profiles with limit conflicts.

## 6. Preset Packs

Preset packs save highlight categories and excludes so they can be loaded, shared, or backed up.

### Load a built-in or saved pack

1. Open the HUD and find **Preset Pack Builder, Loader & I/O**.
2. Select a pack.
3. Choose **Load Pack**.

Built-in choices include Sensory & Sensation, Poly/Sober/Neurodivergent, and
Exclude Heavy BDSM & Swap Dynamics.

### Save a custom pack

1. Configure the current categories and excludes.
2. Enter a pack name.
3. Choose **Save Pack**.

### Import or export

- **Export Pack .json** downloads only the current custom preset pack.
- **Import Pack .json** loads a pack file.
- Pack imports are sanitized and deduplicated.

## 7. Profile CRM Controls

On profile pages and supported card overlays, the script adds CRM controls.

### Pipeline stages

| Stage | Meaning |
| --- | --- |
| `Shortlisted` | Keep for closer review. |
| `Messaged` | Initial contact sent. |
| `Talking` | Active conversation underway. |
| `Met IRL` | You have met in person. |
| `Passed` | Deliberately hide or deprioritize. |

Use the stage dropdown to set or clear a stage. **Shortlist** and **Pass** are also available as
quick toggles.

### Profile actions

- **Gender:** set an automatic or manual gender classification.
- **Age:** set an age override or reset it to automatic detection.
- **Note:** store a private browser-only note.
- **Pass:** mark a profile as Passed.
- **Open:** with keyboard navigation, open the focused profile in a background tab.

Profile bars can be pinned or unpinned while scrolling.

### Viewed and contacted dates

The script tracks `lastSeen` and `lastContacted` metadata where it can. In the dashboard,
Messaged or Talking profiles become **Follow-Up Due** after five days since the last contacted
date.

## 8. Self-Profile Learning

Visit your own profile to let the script read the data FetLife already displays in the page.

The profile bar shows:

- Fetishes marked Into
- Hard and soft limits
- Groups
- Other learned profile attributes

Use **Learn From My Profile** in the HUD or **Auto-Configure Filters From My Profile** on the
profile bar to:

- infer gender preferences from Orientation
- infer the local region from Location
- add Into fetishes as Shared Kink highlights
- add hard limits to Excludes
- add soft limits to warning categories

Enable **Auto-sync my Fetishes & Limits when visiting my profile** if updates should happen
automatically each time you visit.

## 9. Local CRM Dashboard

Open the dashboard with `Alt+C` or the HUD's **CRM** button.

The dashboard combines the CRM records and profile cache. It is local and searchable.

### Search and filters

Search handles, locations, groups, notes, About text, writings, fetishes, and limits.

Available filters include:

- Pipeline stage
- Gender
- Relationship
- Minimum and maximum age
- Highlight category
- Has Excluded Term
- Has Limit Conflict
- Hide Excludes
- Local Region Only
- Follow-Up Due
- Social relationships
- Cached or uncached state
- About present or missing

The tabs include All, Shortlisted, Messaged, Talking, Met IRL, Social, Notes, Cached,
About ✓, No About, and Passed.

### Sort order

- **Most Categories Matched**
- **Pipeline Stage & Notes**
- **Most Recent**
- **Username (A–Z)**

### Profile cards

Each result shows profile metadata, match badges, stage, private note, and cache summary.
The cache panel can switch among About, Fetishes & Limits, Writings, Groups, and Full Cache.
Notes and pipeline/gender controls can be edited inline.

### Exports

- **Download .md** exports the current filtered result set as a Markdown dossier.
- **Download .json** downloads the full CRM backup.

## 10. Card and Overlay Modes

### Overlay modes

- **Full:** controls and descriptive badges
- **Compact:** smaller controls
- **Minimal:** slim strip
- **Off:** no overlay

Use `V` to cycle through Full, Compact, Minimal, and Off. Individual card overlays can be
expanded or condensed where the controls are shown.

### Filtered card behavior

- **Remove:** layout-safe hiding without normal card collapse
- **Dim:** keep the card visible at configurable opacity

Explore tiles with unknown locations are protected by the local-region setting to avoid
interference with infinite-scroll masonry grids.

## 11. Comments and Inbox

The script can filter:

- Low-effort or unsolicited comments
- Comments containing configured scam or creeper keywords
- Comments on posts and in group threads
- Inbox and conversation threads

Configure:

- **Filter Inbox / Conversations list**
- **Filter comments on posts**
- **Auto-hide threads from Passed profiles**
- Inbox action: Dim or Remove
- Low-effort opener threshold
- Creeper / scam keyword list

Flagged comments can be revealed individually. Social and CRM exemptions protect Friends,
Following profiles, and profiles with active CRM states or private notes.

The Inbox/Chat Dock CRM strip can show demographics, match dots, limit conflicts, shared groups,
pipeline stage, gender override, and private notes. Updates pause while users scroll or type.

## 12. Keyboard Shortcuts

Keyboard navigation pauses inside text inputs, editors, Shadow DOM fields, and other text-entry
contexts.

| Default | Action |
| --- | --- |
| `Alt+C` | Open or close CRM |
| `v` | Cycle global overlay view |
| `j` | Focus next visible card |
| `k` | Focus previous visible card |
| `m` | Switch the focused overlay between Minimal and Full |
| `s` | Toggle Shortlist on the focused card |
| `x` | Pass or hide the focused card |
| `f` | Cycle gender override: Female, Male, Other, Auto |
| `n` | Edit the private note on the focused card |
| `o` | Open the focused profile in a background tab |

Every keybind can be remapped or disabled in **Remappable Keybinds**. Use **Reset Keys** to
restore defaults.

## 13. Outreach Templates

The script provides customizable outreach templates using `{username}`.

Example:

```text
Hello {username}. Your About section mentions interests we may share.
```

Templates can be displayed in supported profile, Inbox, or Chat Dock contexts. Where a composer
is supported, the script inserts the template. Otherwise, use the copy action.

Use **Reset** to restore the starter templates.

## 14. Storage and Maintenance

The script stores settings, CRM records, preset packs, templates, and cached profile data in
Violentmonkey storage when available. It falls back to `localStorage` when needed.

Available maintenance actions:

| Action | Effect |
| --- | --- |
| `Purge Non-Matching Cache` | Remove unnoted profiles that no longer match display settings. |
| `Slim Storage` | Deduplicate records and reduce heavy prose in Passed profiles. |
| `Prune Expired` | Remove expired cache entries; tracked, social, and noted profiles are protected. |
| `Clear Cache` | Remove cached profile bios without removing CRM stages or private notes. |
| `Download .json` | Back up settings, CRM users, cache, self-profile data, and custom content. |
| `Load .json` | Restore the backup sections present in a valid JSON file. |

Cache retention defaults to 14 days and can be set from 1–90 days.

### Backup advice

Create a JSON backup before changing browser profiles, reinstalling Violentmonkey, clearing
browser data, or moving to another computer. Download `.json` from the HUD or dashboard.

JSON backup can restore settings and data on FetLife; it does not recover deleted browser
storage outside the script's own import/export flow.

## 15. Privacy

FetLife CRM is independent and is not affiliated with, endorsed by, or supported by FetLife.

The script reads content from FetLife pages already open in your signed-in browser session.
It does not send CRM records to an external server or make background profile API requests.
Opening profiles, batch opening tabs, and saving content remain local actions.

Browser storage is not encrypted by the script. Anyone who can access your browser profile or
Violentmonkey storage may be able to read private notes and cached profile content.

Use the tool only with content you are authorized to view and comply with FetLife's Terms of
Service and applicable local laws.

## 16. Troubleshooting

### No HUD appears

- Confirm Violentmonkey is enabled.
- Confirm the userscript is enabled.
- Confirm the script URL matches start with `https://fetlife.com/` or a FetLife subdomain.
- Refresh FetLife after saving.
- Open Violentmonkey's log for script errors.

### Profiles are not filtered

- Confirm **Active** is selected rather than **Paused**.
- Open the HUD and verify the relevant category, age, gender, local region, or relationship rule.
- Switch from Dim to Remove only after confirming the rule is matching the correct content.
- Check whether a Friend, Following, Shortlisted, Interacted, or Noted exemption is keeping the
  profile visible.
- Open the profile once so its structured data can enter the cache.

### The dashboard is empty

Visit profiles, add CRM states or notes, or wait for FetLife cards to be encountered in normal
browsing. The dashboard is built from local CRM records and cached profile data.

### Passed profiles do not show

Use **Showing Passed** in the HUD. Passed profiles remain hidden until reveal is explicitly
enabled.

### Filters remove cards too aggressively

- Switch to **Dim**.
- Disable **Hide cached profiles with no About**.
- Remove overly broad excluded terms.
- Enable social and CRM exemptions.
- Adjust the local-region list.
- Keep **Passed Filtered** enabled if Passed profiles should remain hidden.

### A backup will not load

Confirm the file has a `.json` extension and was created by the script's
**Download .json** action. Invalid JSON or incompatible backup structure will be rejected.
