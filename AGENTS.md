# AGENTS.md

This file provides guidance to AI coding assistants (Vibe, Claude, etc.) when working with code in this repository.

## Project Overview

**Mucbook** - The Munich Ukulele Collective Songbook, a fork of the UkeGeeks Scriptasaurus project. This is a web-based application for creating, editing, and displaying ukulele songs with chord diagrams using the ChordPro markup format.

The application serves as a digital songbook for the Munich Ukulele Collective, allowing members to manage songs, create setlists, and generate PDF outputs.

## Architecture

### Frontend Stack
- **Vanilla JavaScript** with **jQuery 1.9.1**
- **ACE Editor** for code editing with custom ChordPro syntax highlighting
- **Bootstrap Typeahead** for autocomplete functionality
- **Canvas-based rendering** for chord diagram visualization
- **LESS** source files compiled to CSS
- Files: `/src/js/` (legacy source - **NO LONGER USED**), `/js/` (deployed), `/src/less/` (legacy styles - **NO LONGER USED**), `/css/` (deployed)

### Backend Stack
- **PHP 5.3+** with custom MVC-like architecture
- **File-based storage** - No database; songs stored as `.cpm.txt` files
- **Simple authentication** system with hardcoded accounts in `Config.php`
- **PDF generation** capabilities
- Entry point: `music.php` (bootstraps via `ugsphp/Ugs.php`)

### Key Directories

| Directory | Purpose |
|-----------|---------|
| `/cpm/` | ChordPro song files (`.cpm.txt` format) and setlists |
| `/ugsphp/` | PHP backend (MVC structure: builders, viewmodels, views, classes) |
| `/src/js/` | **LEGACY** - Original source JavaScript files (no longer used) |
| `/src/less/` | **LEGACY** - Original LESS stylesheets (no longer used) |
| `/js/` | Deployed JavaScript (including merged files) |
| `/css/` | Deployed CSS (including merged files) |
| `/songs/` | Legacy HTML song files |
| `/Templates/` | Template files |

## File Formats

### Songs
- **Format**: ChordPro markup (`.cpm.txt` files)
- **Location**: `/cpm/` directory
- **Metadata**: Uses directives like `{title:}`, `{artist:}`, `{subtitle:}`, `{tempo:}`, `{gema:}`
- **Chords**: Square bracket notation `[C]`, `[G7]`, `[Am]`
- **Structure**: Supports `{start_of_chorus}`, `{end_of_chorus}`, `{comment:}`, columns, etc.

### Setlists
- **Format**: JSON files
- **Location**: `/cpm/setlists/`
- **Features**: Song references, leader assignments, transpose settings

### Configuration
- **Main Config**: `ugsphp/Config.php` - PHP constants for app settings
- **Settings**: `ugsphp/settings.json_example` - Example JSON settings
- **Accounts**: Hardcoded in `Config.php` (lines 97-119)

### Videos
- **Tutorial/Playalong videos**: Served via `video.php`
- **Storage**: Expected in `/cpm/Videos/` directory
- **Naming**: `{songname}.tutorial.{ext}` or `{songname}.playalong.{ext}`
- **Formats**: MP4, WebM, OGG, MOV supported

## Development Workflow

### Build Process
- **Manual compilation**: JavaScript and CSS are compiled/minified and checked into version control
- **No build tool**: Uses manual process (no webpack, gulp, etc.)
- **LESS compilation**: Required for CSS (external compiler needed)

### Merged Files (Currently Deployed)

**IMPORTANT**: The source files in `/src/js/` and `/src/less/` are **no longer used**. All development should work directly with the merged files below.

**JavaScript Merged Files:**
- `js/ugsEditorPlus.merged.js` - Merged from original `src/js/editor/*.js` files
- `js/ukeGeeks.scriptasaurus.merged.js` - Merged from original `src/js/scriptasaurus/*.js` files

**CSS Merged Files:**
- `css/ugsEditorPlus.merged.css` - Generated from `src/less/ugsEditorPlus_merged.less`

**LESS Merge Manifest:**
- `src/less/ugsEditorPlus_merged.less` - Import file that references all editor LESS files

**When editing code, modify the merged files in `/js/` and `/css/`, NOT the legacy source files in `/src/`.**

### Key Files to Understand

**Backend (PHP):**
- `music.php` - Main entry point
- `ugsphp/Ugs.php` - MVC Controller
- `ugsphp/Config.php` - Application configuration
- `ugsphp/classes/Actions.php` - Action routing
- `ugsphp/builders/` - ViewModel builders
- `ugsphp/viewmodels/` - ViewModel classes
- `ugsphp/views/` - PHP templates

**Frontend (JavaScript) - USE MERGED FILES:**
- `js/ugsEditorPlus.merged.js` - Song editor functionality (merged from legacy `src/js/editor/*.js`)
- `js/ukeGeeks.scriptasaurus.merged.js` - Core library, ChordPro parsing, chord rendering (merged from legacy `src/js/scriptasaurus/*.js`)
- `js/ace/` - ACE Editor integration
- `js/startup.js` - Initialization and metronome functionality

**ChordPro Processing (in merged files):**
- ChordPro file parsing is in `js/ukeGeeks.scriptasaurus.merged.js`
- Transposition logic is in `js/ukeGeeks.scriptasaurus.merged.js`
- Tablature support is in `js/ukeGeeks.scriptasaurus.merged.js`

## Recent Features & Changes

Based on recent git history, active development includes:

1. **Video Support** (`d9e2e79`, `video.php`) - Streaming tutorial and playalong videos
2. **Print Improvements** (`79ba57d`, `e098d71`, `4b74032`, `b12e15d`) - Tempo display, GEMA number, font sizing for printed output
3. **Setlist Management** (`918a58e`, `fcae179`, `b1be231`, `c5302fe`, `007734c`, `4f1b50c`) - Google Docs import, transpose, leader assignments, song ordering
4. **Session Persistence** (`cb39772`) - Remembering user preferences via URL parameters
5. **Chord Fixes** (`2e83379`) - Dm6 chord shape correction
6. **Tag Standardization** (`1fec2a1`) - Changed `{bpm}` to `{tempo}` to match ChordPro standard
7. **Mobile Fixes** (`8c4dc01`) - Inline CSS to fix mobile browser issues

## ChordPro Markup Reference

### Common Directives
- `{title: Song Title}` - Song title
- `{artist: Artist Name}` - Artist
- `{album: Album}` - Album name
- `{subtitle: Subtitle}` - Subtitle
- `{tempo: 120}` - Tempo in BPM
- `{gema: 123456}` - GEMA number (German performance rights)
- `{comment: Text}` - Section comment
- `{start_of_chorus}` / `{end_of_chorus}` - Chorus section
- `{sot}` / `{eot}` - Alternative chorus markers

### Chord Syntax
- `[C]` - C major chord
- `[Cm]` - C minor
- `[C7]` - C dominant 7th
- `[Cmaj7]` - C major 7th
- `[Cm7]` - C minor 7th
- `[Cadd9]` - C add 9th
- `[C/E]` - C over E (slash chord)

### Formatting
- `# comment` - Hidden comments (not rendered)
- `//` - Line break
- `|` - Column separator for multi-column layouts

## Testing & Quality Assurance

### Manual Testing
- Open songs in browser: `music.php?action=song&file={filename}`
- Edit songs: `music.php?action=edit&file={filename}`
- View setlists: `music.php?action=setlist`
- Test chord rendering: Verify canvas-based chord diagrams display correctly
- Test transpose: Use transpose buttons in editor

### Common Issues
- **JavaScript errors**: Check browser console for ACE Editor or jQuery issues
- **Chord parsing**: Verify chord syntax matches expected format
- **File permissions**: Ensure `/cpm/` directory and files are readable
- **Authentication**: Login required when `IsLoginRequired = true` in Config.php

## Editor Features

The song editor provides:
- **Syntax highlighting** for ChordPro markup
- **Live preview** of chord diagrams
- **Chord builder** tool (canvas-based)
- **Transpose** functionality
- **Autocomplete** for chord names
- **Typeahead** for song titles
- **Reformat** tools for layout

## Authentication System

Simple file-based authentication in `Config.php`:
- **Accounts**: Array of user objects with username, password, display name
- **Permissions**: `isActive` (can login), `mayEdit` (can edit songs)
- **Login**: Only required when `Config::IsLoginRequired = true`
- **Default accounts**: admin/12345 (edit), guest/12345 (view-only)

## PDF Generation

Configured via `Config::createPDFscriptPath` (currently commented out). PDF generation is an external script that processes ChordPro files.

## Coding Conventions

### PHP
- Custom MVC pattern: Controller (`Ugs.php`) → Builder → ViewModel → View
- Actions defined in `Actions.php` enum-style class
- ViewModel classes in `viewmodels/` directory
- Builder classes in `builders/` directory
- View templates in `views/` directory

### JavaScript
- Namespaced under `ukeGeeks` or `ugsEditorPlus`
- jQuery used extensively (1.9.1)
- ACE Editor integration for song editing
- Canvas for chord diagram rendering

### CSS
- Built from LESS source files (legacy process)
- `css/ugsEditorPlus.merged.css` - Deployed merged CSS from legacy LESS files
- Multiple CSS files for different components
- Print-specific styles in `*.print.css` files

## Deployment Notes

- **Apache**: Recommended web server (ModRewrite support available)
- **PHP**: 5.3+ required
- **File structure**: Must preserve directory hierarchy
- **Permissions**: Web server needs read access to `/cpm/`, write access if editing enabled
- **ModRewrite**: Optional, controlled by `Config::UseModRewrite`

### Production Server Setup (Linux)

**Server Environment:**
- **OS**: Linux (production server)
- **Web Server**: Apache with mod_rewrite enabled
- **Path Redirection**: Active via mod_rewrite rules

**ModRewrite Configuration:**
- Enable path redirection by setting `Config::UseModRewrite = true` in `ugsphp/Config.php`
- Rename `htaccess.txt` to `.htaccess` in the project root for Apache to load the rewrite rules
- The `htaccess.txt` file contains rewrite rules that convert clean URLs (e.g., `/songbook/songname`) to query string URLs (e.g., `/music.php?action=song&song=songname`)

**Rewrite Rules Include:**
- `/songbook/` → `music.php?action=songbook`
- `/songbook/{song}` → `music.php?action=song&song={song}`
- `/source/{song}` → `music.php?action=source&song={song}`
- `/edit/{song}` → `music.php?action=edit&song={song}`
- `/setlist/` → `music.php?action=setlist`
- `/video/` → `music.php?action=video`
- And other action routes

**URL Generation:**
- The `Ugs::MakeUri()` method in `ugsphp/Ugs.php` automatically generates the correct URL format based on the `UseModRewrite` setting
- When `UseModRewrite = true`, it generates clean paths (e.g., `/songbook/songname`)
- When `UseModRewrite = false`, it generates query string URLs (e.g., `/music.php?action=song&song=songname`)

**Linux-Specific Notes:**
- Ensure Apache `mod_rewrite` module is enabled: `sudo a2enmod rewrite`
- File permissions must allow Apache to read `.htaccess` files
- The `StaticsPrefix` and `Subdirectory` constants in `Config.php` can be adjusted if the app is not installed at the document root

## Troubleshooting Tips

1. **White screen**: Check PHP error logs, enable error reporting
2. **Chords not displaying**: Verify JavaScript console for parsing errors
3. **Songs not loading**: Check file permissions on `/cpm/` directory
4. **Editor not working**: Ensure ACE Editor files are present in `/js/ace/`
5. **Setlists not saving**: Verify JSON syntax in setlist files

## Useful Git Commands

```bash
# View recent changes
git log --oneline -20

# See changes to specific files
git log --oneline -p -- path/to/file

# View diff for recent commits
git diff HEAD~5 --stat
```

## Resources

- [Original UkeGeeks Project](https://github.com/buzcarter/UkeGeeks)
- [UkeGeeks Website](http://ukegeeks.com)
- [User Guide & ChordPro Reference](http://blog.ukegeeks.com/users-guide/)
- [Technical Tips](http://blog.ukegeeks.com/technical-reference/)
