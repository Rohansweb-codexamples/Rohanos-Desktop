# RohanOS Desktop

A completely fresh, browser-based desktop environment. This repository is an independent rebuild and does not depend on the legacy RohanOS codebase.

## Design direction

- **Windows:** desktop-first workflow, application windows, taskbar and familiar controls.
- **Google:** clean search-first browser concept, rounded surfaces and approachable visual language.
- **Linux:** alternative dock/taskbar layouts, workspaces concept and developer terminal.

## Run

Open `index.html` in a modern browser, or deploy the repository as a static site (GitHub Pages or another static host). No build step or package installation is required.

## Included in this first foundation

- First-run setup with display name, taskbar style and wallpaper selection.
- Desktop shell with Start launcher, app shortcuts, system tray and clock.
- Draggable, resizable, minimisable and maximisable application windows.
- Settings for appearance, wallpaper, taskbar style, position and size.
- Files mock-up, local Notes, Calculator, Terminal and Browser start page.
- Quick settings panel and responsive layout for smaller screens.
- Local browser storage for setup, notes and personalisation.

## Important boundaries

This is a browser-based desktop simulation, not a native operating system. The browser app is a UI shell and does not yet provide unrestricted access to the host filesystem, real system controls, real external-site navigation, cloud identity, or multi-device sync. Those require explicit browser APIs, backend services and security design.

## Roadmap

1. Desktop shell and first-run setup.
2. Window manager, snap layouts, workspaces and multi-monitor behaviour.
3. Complete theme, wallpaper and lock-screen gallery.
4. Full browser with real navigation, profiles, cookies and extension model.
5. Real file storage and Nexora account/cloud integration.
6. App platform, accessibility, security and automated testing.
