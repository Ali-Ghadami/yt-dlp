# yt-dlp Desktop UI MVP Spec

This document defines the MVP desktop UI for a modern Electron application built around yt-dlp. The intent is a polished, beginner-friendly commercial product that feels closer to Linear, Raycast, Arc, Notion, Vercel, Framer, and macOS apps than to traditional desktop software.

The UI should make the common path obvious: paste a URL, analyze it, adjust a small set of download choices, then start the download in one flow. Advanced controls stay available, but hidden behind progressive disclosure.

## Product Principles

- Keep the first successful download within 2 to 3 clicks.
- Prefer progressive disclosure over dense forms.
- Default to safe, sensible settings for beginners.
- Keep visual noise low and information density balanced.
- Use strong hierarchy, soft depth, and clear motion to communicate state.
- Design for desktop-first use, with a responsive secondary layout for smaller windows.

## Application Shell

### Global Layout

- Left sidebar, 280 px default width, collapsible to 88 px.
- Main content area with a centered max width for dashboard-style pages.
- Top utility bar with search, command palette access, and status indicators.
- Bottom utility strip in sidebar for version, ffmpeg status, and update badge.

### Sidebar Navigation

Only these destinations appear in the primary nav:

- Dashboard
- Downloads
- Queue
- History
- Settings

Sidebar behavior:

- Active item uses a subtle glass highlight and left accent rail.
- Hover states should be soft and low contrast.
- Bottom section shows:
  - yt-dlp version
  - ffmpeg status
  - Update available badge

### Top Bar

- Left: optional window title or breadcrumb.
- Center: global search / command palette trigger.
- Right: notifications, sync/status, profile or app menu.

## Visual System

### Overall Style

- Dark theme only for MVP.
- Glassmorphism used sparingly on surfaces and floating panels.
- Soft gradients for emphasis, never as a full-screen distraction.
- Rounded corners: 20 to 28 px on primary surfaces, 14 to 16 px on controls.
- Gentle shadows and blur to separate layers.
- Minimal borders, mostly 1 px translucent separators.
- Use motion for state changes, not decoration.

### Color Palette

Base tokens:

- `bg-0`: #0B0E14
- `bg-1`: #111522
- `bg-2`: #151B2B
- `surface-1`: rgba(255, 255, 255, 0.04)
- `surface-2`: rgba(255, 255, 255, 0.07)
- `border-1`: rgba(255, 255, 255, 0.08)
- `border-2`: rgba(255, 255, 255, 0.14)
- `text-primary`: #F4F7FB
- `text-secondary`: #A6B0C3
- `text-tertiary`: #6F7A90

Accent tokens:

- `accent-primary`: #7C8CFF
- `accent-secondary`: #55D6BE
- `accent-warning`: #F2C94C
- `accent-danger`: #FF6B6B
- `accent-success`: #2ED47A

Utility tokens:

- `progress-track`: rgba(255, 255, 255, 0.08)
- `progress-fill`: linear-gradient(90deg, #7C8CFF 0%, #55D6BE 100%)
- `gradient-hero`: linear-gradient(135deg, rgba(124, 140, 255, 0.22), rgba(85, 214, 190, 0.16))
- `gradient-card`: linear-gradient(180deg, rgba(255, 255, 255, 0.06), rgba(255, 255, 255, 0.03))

Status colors:

- Waiting: muted slate
- Downloading: accent-primary
- Completed: accent-success
- Failed: accent-danger
- Paused: accent-warning

### Typography Scale

Use a modern, high-legibility sans such as Inter, SF Pro, or a comparable system-compatible stack.

- Display: 40/48, semibold
- H1: 32/40, semibold
- H2: 24/32, semibold
- H3: 20/28, semibold
- Body large: 16/24, regular
- Body: 14/20, regular
- Caption: 12/16, medium
- Mono command text: 13/20, medium

### Spacing System

Use an 8 px base scale.

- 4 px: fine spacing
- 8 px: compact spacing
- 12 px: control internals
- 16 px: standard section spacing
- 24 px: card padding
- 32 px: major section spacing
- 48 px: page section spacing

### Icon Usage

- Use a single thin-line icon family with consistent stroke weight.
- Icons should support 16, 20, and 24 px sizes.
- Status icons should be paired with labels, not used alone.
- Avoid decorative icon overload; only add icons where they improve scanning.

## Motion Guidelines

- Duration: 120 to 180 ms for control changes.
- Duration: 180 to 240 ms for page or panel transitions.
- Easing: use a standard ease-out curve for entry, ease-in for exit.
- Hero cards and empty states may animate with subtle fade and rise.
- Loading states use skeleton shimmer, not spinner dependency.
- Download progress uses smooth fill interpolation.
- Success states use brief green confirmation and optional folder reveal.

## Responsive Behavior

- Desktop-first layout with a minimum comfortable width of 1180 px.
- Below 1280 px, reduce sidebar width and compress some metadata blocks.
- Below 1100 px, stack analysis and configuration cards vertically.
- Below 900 px, collapse the sidebar into icon-only mode.
- Preserve all core actions; do not hide the main URL input on smaller desktop windows.

## Component Library

### Buttons

- Primary button: filled accent gradient, large radius, bold label.
- Secondary button: translucent surface with border.
- Tertiary button: text button for low-emphasis actions.
- Destructive button: subtle red tint only when needed.
- Large primary CTA reserved for Start Download.

### Cards

- Use glass surface, faint border, and soft shadow.
- Primary cards contain title, metadata, and a structured body.
- Secondary cards are lighter and more compact.

### Dropdowns

- Floating surface with blur and clear hover state.
- Show a short helper line when choices are not self-explanatory.

### Segmented Controls

- Use for Video / Audio toggle and other binary mode switches.
- Active state should be filled, not just underlined.

### Progress Bars

- Thin for table rows, thicker for cards and downloads.
- Include percent labels only when useful.

### Badges

- Small, rounded, high-contrast labels.
- Use for status, update availability, and platform labels.

### Context Menus

- Used on downloads, queue rows, and history entries.
- Keep actions grouped by intent: open, manage, troubleshoot, remove.

### Toast Notifications

- Short-lived, bottom-right placement.
- Support success, warning, error, and info.

### Dialogs

- Use for destructive actions, profile resets, and advanced confirmations.
- Dialogs should have one primary action and one dismiss action.

### Command Palette

- Global shortcut: Cmd/Ctrl+K.
- Support actions like Analyze URL, Start Download, Open Folder, Toggle Theme, and Search History.

### Search Bar

- Used in History and optionally Queue.
- Should support fuzzy search and simple filtering.

## Empty States

Empty states should feel helpful, not blank.

- Use a simple illustration or abstract device-like graphic.
- Explain what the user can do next in one sentence.
- Offer one primary suggested action.
- If relevant, include a second lower-emphasis action.

Examples:

- Dashboard empty state: paste a URL to begin.
- Queue empty state: add downloads from Dashboard.
- History empty state: completed downloads will appear here.

## Loading States

- Use skeleton loaders for analysis cards, tables, and settings sections.
- The main hero input should remain interactive if possible.
- Command generation can show a blurred placeholder while analysis completes.
- Progress feedback should start immediately after analysis or download initiation.

## Error States

- Errors should be friendly, direct, and actionable.
- Show what failed, why it likely failed, and what to try next.
- Provide Retry when the issue is transient.
- Provide Diagnostic Details for advanced users.
- Keep technical logs collapsible.

## Success States

- Use a green confirmation banner or toast after successful completion.
- Animate the download row to completed state.
- Offer Open Folder and Copy Path actions immediately.
- Celebrate completion lightly, never with heavy confetti.

## Accessibility

- Meet WCAG AA contrast minimums.
- Every control must be keyboard reachable.
- Focus indicators must be visible and distinct.
- Screen reader labels should describe intent, not just control type.
- Ensure tooltip content is available to assistive technology.
- High contrast mode should remain usable without flattening the visual hierarchy.

## Information Architecture

### Dashboard

Dashboard is the main working surface and should combine the following into one flow:

1. Hero prompt.
2. URL input.
3. Analysis results.
4. Download configuration.
5. Generated command.
6. Start Download and Save Profile actions.

### Downloads

Downloads is a live operational view with a table layout for monitoring active and completed jobs.

### Queue

Queue is for ordering future jobs, adjusting priority, and batch management.

### History

History is a searchable record of completed and failed jobs with export support.

### Settings

Settings contains basic preferences by default and hides advanced options behind expansion panels.

## Dashboard Layout

### Hero Section

Structure:

- Title: Download anything with yt-dlp
- Subtitle: Paste any video, playlist, channel, or audio URL and generate the perfect download configuration.
- Primary input: large, rounded URL field
- Buttons: Analyze, Paste, Clear

Design details:

- The hero should feel like a focused workspace, not a form.
- Input field should be visually dominant with a subtle glow on focus.
- Paste button can be filled with a softer emphasis than Analyze.
- Clear should be tertiary and only visible when text exists.

### Analysis Card

After Analyze, show a content summary card with:

- Thumbnail
- Title
- Uploader
- Duration
- Platform
- Playlist or Video
- Live or Recorded
- Available subtitles
- Available audio languages
- Formats count

Behavior:

- The card can appear with a reveal animation.
- Metadata should be grouped into chips or rows for quick scanning.
- If the item is a playlist, show playlist size and estimated complexity.

### Download Configuration

Section title: Download Options

Controls:

- Video / Audio toggle
- Quality dropdown: Best, 1080p, 720p, 480p
- Container: MP4, MKV, WEBM
- Audio format: MP3, AAC, FLAC, M4A
- Audio quality slider
- Subtitle checkbox
- Embed subtitles
- Embed thumbnail
- Embed metadata
- Write description
- Write info json
- Playlist checkbox
- Download archive checkbox
- Cookies
- Proxy
- Output folder picker
- Filename template

Behavior:

- Keep the first 5 to 7 options visible by default.
- Move cookies, proxy, archive, and filename template into an advanced accordion.
- Use helper tooltips on every advanced option.
- Defaults should be safe and predictable.

### Generated Command

- Show a real-time yt-dlp command in a code block style panel.
- Include Copy and Reset actions.
- The command should update immediately when options change.
- If the command becomes long, allow horizontal scrolling with a soft fade edge.

### Download CTA

- Large primary button: Start Download
- Secondary button: Save Profile

Behavior:

- Start Download should be sticky within the dashboard card stack on larger windows.
- Save Profile creates a reusable configuration preset.

## Downloads Page

### Table Columns

- Status
- Title
- Progress
- Speed
- ETA
- Size
- Destination
- Actions

### Status Badges

- Waiting
- Downloading
- Completed
- Failed
- Paused

### Row Behavior

- Clicking a row opens details.
- Actions should include retry, pause, resume, reveal folder, copy command, and remove.
- Progress should be visually readable at a glance.
- Long titles should truncate gracefully with hover reveal.

### Operational Feel

- This page should resemble a modern job monitor.
- Show active progress clearly and keep failures easy to triage.
- Successful items should remain scannable without overpowering active jobs.

## Queue Page

### Core Interactions

- Sortable queue with drag and drop.
- Priority controls.
- Remove.
- Retry.
- Pause.

### Layout

- Use a reorderable list or dense card list depending on window width.
- Display intended start order and priority clearly.
- Keep future jobs visually distinct from active jobs.

### Behavioral Rules

- Drag and drop should provide obvious insertion feedback.
- Priority changes should be available via keyboard and context menu.
- Batch actions should work on selected items.

## History Page

### Tools

- Search
- Filters
- Date
- Platform
- Status
- Export history

### Layout

- Search bar at the top.
- Filter chips or a compact filter bar below.
- Results table or card list with status, title, date, and destination.

### Behavior

- History should support re-download and open folder actions.
- Failed jobs should expose diagnostics and a retry shortcut.
- Export should support a simple file format suitable for troubleshooting and archiving.

## Settings Page

### General

- Theme
- Language
- Auto updates

### Downloads

- Default folder
- Concurrent downloads
- Bandwidth limit

### Advanced

- yt-dlp executable path
- ffmpeg path
- Custom arguments
- Check for updates

### Settings UX

- General settings visible by default.
- Advanced settings hidden behind expandable sections.
- Tooltips on every advanced option.
- Use descriptive helper copy for non-obvious settings.

### Progressive Disclosure Pattern

- Show a short summary line on collapsed advanced groups.
- Add an inline learn more link or tooltip trigger.
- Preserve form state when expanding and collapsing.

## Command Generation Rules

- Generate commands from the current configuration in real time.
- Keep the command readable with line wrapping or soft scroll.
- Prefer explicit flags over implicit ambiguity.
- Include only relevant flags for the current mode.
- Surface the output folder, format, and subtitle-related flags clearly.

## Toast, Dialog, and Tooltip Guidelines

- Toasts confirm non-blocking outcomes.
- Dialogs are reserved for destructive or high-commitment actions.
- Tooltips explain advanced choices and rare terms.
- Do not use tooltips to replace essential labels.

## Keyboard Shortcuts

- Cmd/Ctrl+K: Command palette
- Cmd/Ctrl+L: Focus URL input
- Enter: Analyze or confirm primary action
- Esc: Dismiss dialogs or clear transient focus
- Cmd/Ctrl+1 through 5: Switch primary nav sections
- Space: Play/pause style toggle where relevant in queue or downloads controls

## Implementation Notes for React + Electron + TailwindCSS + TypeScript

- Use a token-driven component system so the UI stays consistent.
- Keep page shells and reusable surfaces separate from content modules.
- Prefer data-driven controls for download options and settings.
- Build table rows and queue items as stateful, reusable primitives.
- Keep advanced options in collapsible panels to control complexity.
- Use Electron for file picking, clipboard access, update checks, and native dialogs.

## Suggested Design Tokens

### Radii

- `radius-xs`: 10 px
- `radius-sm`: 14 px
- `radius-md`: 20 px
- `radius-lg`: 24 px
- `radius-xl`: 28 px

### Shadows

- `shadow-soft`: 0 10px 30px rgba(0, 0, 0, 0.22)
- `shadow-float`: 0 18px 60px rgba(0, 0, 0, 0.34)
- `shadow-glow`: 0 0 0 1px rgba(124, 140, 255, 0.18), 0 12px 40px rgba(124, 140, 255, 0.12)

### Border Weights

- Default border: 1 px translucent
- Focus border: 1 px accent with glow
- Divider: 1 px low-opacity line

### Layout Tokens

- `sidebar-width`: 280 px
- `sidebar-collapsed`: 88 px
- `content-max-width`: 1440 px
- `hero-max-width`: 920 px
- `table-row-height`: 56 px
- `control-height`: 44 px
- `control-height-lg`: 52 px

## Core User Flows

### Beginner Flow

1. Paste URL.
2. Click Analyze.
3. Review auto-detected options.
4. Click Start Download.

### Power User Flow

1. Paste URL.
2. Open command palette or advanced panel.
3. Adjust profile, proxy, cookies, or custom arguments.
4. Save profile or start download.

### Error Recovery Flow

1. Show friendly error card.
2. Expose retry action.
3. Surface diagnostics behind a disclosure.
4. Keep the user on the same screen with their configuration intact.

## MVP Scope Guardrails

- Keep account systems out of MVP unless required by sync features later.
- Do not add social feeds, analytics dashboards, or community surfaces.
- Do not introduce unnecessary multi-step setup before first use.
- Keep the product centered on downloading, queueing, and managing results.

## Visual Summary

The final experience should feel like a calm, premium desktop control surface. The dashboard is the center of gravity, the downloads page is the live ops view, the queue page is the organizer, history is the memory, and settings stay quiet until needed. The overall effect should be trustworthy, fast, and elegant enough to feel like a commercial product on day one.
