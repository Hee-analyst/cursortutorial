# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a personal portfolio website project for 신희찬 (Shin Hee-chan), a 4th-year university student interested in programming. The project is a single-page application built with pure HTML, CSS, and vanilla JavaScript - no build tools or frameworks are used.

## Architecture

**Single File Structure**: The entire application is contained in `index.html` with embedded CSS and JavaScript. There are no separate source files, no build process, and no dependencies.

**Key Components**:
- Hero section with animated 3D title and rotating cube
- About Me section with profile placeholder
- Skills grid with 4 skill cards (Programming, Design, Development, Data)
- Projects grid with 3 placeholder project cards
- Contact section with 4 social media link placeholders

**3D Effects**: The site uses CSS 3D transforms extensively:
- `perspective` and `transform-style: preserve-3d` for 3D card effects
- Mouse-move event handlers for interactive card tilting (index.html:352-370)
- Rotating cube animation using CSS transforms (index.html:70-111)
- Hover effects with `translateZ()` for depth

**Styling Approach**:
- Purple gradient theme (#667eea to #764ba2)
- Glass morphism effects with `backdrop-filter`
- CSS Grid for responsive layouts (skills and projects)
- All styles are inline in the `<style>` tag

## Development

**Viewing the Site**: Simply open `index.html` in a web browser. No server or build step required.

**Language**: Content is in Korean (lang="ko"). The site uses UTF-8 encoding.

**Responsive Design**: The site uses `max-width`, flexbox with `flex-wrap`, and CSS Grid with `auto-fit` for mobile compatibility.

## Modifying Content

Since this is a single HTML file, all edits are made directly in `index.html`:
- Profile information: lines 259-286
- Skills: lines 292-313
- Projects: lines 319-332
- Contact links: lines 341-345 (currently placeholder `#` links)
- JavaScript interactions: lines 351-371

## Git Configuration

The repository uses `main` as the default branch.
