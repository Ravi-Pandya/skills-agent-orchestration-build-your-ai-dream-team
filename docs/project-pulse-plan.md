# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse dashboard as a static, responsive frontend in `app/`. The dashboard will read project records from `app/project-data.json`, render them through `app/index.html`, and use `app/styles.css` for a polished, accessible presentation. `.vscode/launch.json` will provide a deterministic way to open the dashboard in a browser.

The implementation will be coordinated by the Orchestrator. The Designer owns the dashboard's visual and accessibility direction, while the Coder owns the HTML structure, data rendering, and launch configuration.

## Project Pulse goal

Create a polished, responsive Project Pulse dashboard that clearly presents project status, priority, ownership, and progress. The dashboard must be accessible, easy to scan, driven by `app/project-data.json`, and runnable directly from VS Code in a browser.

## Implementation phases

1. **Establish the dashboard structure and data contract**
   - Coder creates `app/index.html` and `app/project-data.json`.
   - The HTML defines the dashboard shell and deterministic hooks such as `.dashboard` and `.project-card`.
   - The JSON defines project fields needed by the view, such as name, status, priority, owner, and progress or deadline.

2. **Create the visual system**
   - Designer creates `app/styles.css`.
   - Style project cards, status badges, priority treatment, typography, spacing, shadows, rounded corners, responsive layouts, and accessible contrast.
   - Preserve semantic HTML and avoid styling elements solely through inaccessible visual cues.

3. **Implement data rendering**
   - Coder updates `app/index.html` to load `app/project-data.json`, handle valid and missing data, and render project cards.
   - Keep the initial view functional and deterministic, with a clear empty-state fallback if there are no projects.

4. **Configure launch behavior**
   - Coder creates `.vscode/launch.json`.
   - Set `cwd` to `${workspaceFolder}/app`.
   - Configure a deterministic launch name and browser URL that open `index.html` directly rather than a directory listing.

5. **Integrate and validate**
   - Orchestrator confirms the HTML, CSS, JSON, and launch configuration form one runnable dashboard.
   - Address visual or behavior problems found during desktop, narrow-screen, accessibility, and error-state checks.

## File assignments

### app/index.html

- **Owner:** Coder
- **Responsibility:** Create the semantic dashboard structure, load `app/project-data.json`, render project data, and provide empty/error-state behavior.
- **Dependencies:** Final JSON field names; CSS hooks for layout and cards.

### app/styles.css

- **Owner:** Designer
- **Responsibility:** Build the polished dashboard visual system and responsive layout. Create clear status and priority affordances and ensure readable contrast, focus states, and spacing.
- **Dependencies:** HTML structure and CSS hook names in `app/index.html`.

### app/project-data.json

- **Owner:** Coder
- **Responsibility:** Provide valid JSON project records for the dashboard and keep field names and values consistent with the rendering code.
- **Dependencies:** The agreed project record shape; HTML rendering implementation.

### .vscode/launch.json

- **Owner:** Coder
- **Responsibility:** Create strict JSON launch configuration with `cwd` set to `${workspaceFolder}/app` and open `index.html` in the browser.
- **Dependencies:** Final `app/index.html` location and a stable browser launch command or URL.

## Team responsibilities

### Designer

- Define information hierarchy and responsive layout.
- Create project cards, status badges, priority treatment, and visual affordances.
- Verify accessibility, contrast, readable spacing, and consistent styling.
- Report design decisions and remaining visual risks.

### Coder

- Implement semantic dashboard markup and project-data loading.
- Keep control flow simple and errors explicit.
- Preserve deterministic behavior and a clear empty/error state.
- Create `.vscode/launch.json` and validate the runnable app.
- Report changed files, validation results, and remaining risks.

### Orchestrator

- Assign disjoint file scopes and prevent overlapping edits.
- Integrate the work from Designer and Coder.
- Verify data contracts, launch behavior, and the first-view appearance.
- Surface blockers and report final status.

## Dependencies

- `app/index.html` must establish the data field names before rendering logic is completed.
- `app/styles.css` depends on stable selectors and hook names from `app/index.html`.
- `app/project-data.json` must remain valid JSON and match the fields consumed by `app/index.html`.
- `.vscode/launch.json` depends on the dashboard files existing and the browser target opening `app/index.html`.
- Integration validation should occur only after all four files are present.

## Parallel work decisions

### Can run in parallel

- The Designer can draft `app/styles.css` while the Coder creates `app/project-data.json`, provided the project card and status hook names are agreed in advance.
- The Coder can prepare `.vscode/launch.json` after the dashboard directory and entry page name are confirmed.
- Documentation and validation planning can proceed alongside implementation.

### Must run sequentially

- The Coder should establish `app/index.html` before the Designer finalizes its selectors and layout.
- Data rendering should follow finalization of the JSON field contract.
- Launch configuration should be verified after `app/index.html` exists.
- Visual polish and final integration should follow the initial runnable implementation.
- The final dashboard review must wait until HTML, CSS, JSON, and launch configuration are complete.

## Validation expectations

- Verify `app/project-data.json` parses as valid JSON.
- Verify the dashboard loads `index.html` directly through the VS Code launch configuration.
- Verify `.vscode/launch.json` is strict JSON, uses `${workspaceFolder}/app` as `cwd`, and opens the dashboard rather than a directory listing.
- Verify project cards render from the JSON with visible status badges and clear priority treatment.
- Verify `.dashboard` and `.project-card` hooks are present and styled.
- Check desktop and narrow/mobile viewport layouts for overflow, wrapping, and usable spacing.
- Check text contrast, keyboard focus, semantic structure, and meaningful status text.
- Verify an empty dataset or malformed/missing data produces a visible, understandable fallback rather than a blank or broken page.
- Confirm no browser console errors occur during a normal load.
