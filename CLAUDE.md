# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static HTML website for ElectroTM, an electrical services business by Cristian Bivolaru in Timișoara, Romania. The site serves as both a business contact page.

## Architecture

### Site Structure
- **index.html** - Main page with electrical services contact info
- **stylesheets/** - CSS styling files
  - `styles.css` - Main site styles with custom overrides for contact layout
  - `pygment_trac.css` - Code syntax highlighting styles (legacy)
  - `stylesheet.css` - Additional styling
- **javascripts/** - Client-side scripts
  - `scale.fix.js` - Mobile viewport scaling fix for iOS devices
  - `main.js` - Additional JavaScript functionality
- **images/** - Static assets (icons, backgrounds)
- **portrait.png** - Main profile image for Cristian Bivolaru

### Content Structure
The site uses a dual-column layout:
- **Left sidebar (header)**: Contact information with red "TM" branding
- **Main section**: Electrician in Timisoara

### Hosting
- Domain: electrotm.com (configured via CNAME)
- Hosted on Vercel (as indicated in footer)

## Development

### Making Changes
This is a static site with no build process. Direct file editing is sufficient:
1. Edit HTML in `index.html` 
2. Modify styles in `stylesheets/styles.css`
3. Update JavaScript in `javascripts/` if needed

### CSS Architecture  
The site uses a responsive design with:
- Base styles in `styles.css` imported from Google Fonts (Lato)
- Custom overrides at the end of `styles.css` for contact information layout
- Mobile-first responsive breakpoints at 960px, 720px, and 480px

### Contact Information Display
The header contact section uses custom CSS overrides to display as a proper bulleted list rather than horizontal navigation buttons. Key styling:
- Header width: 420px (custom override)
- Contact list styled with disc bullets and proper spacing
- Responsive layout maintains functionality on mobile devices

### Key Files to Modify
- **index.html**: Update contact details, content, or page structure
- **stylesheets/styles.css**: Modify visual styling and layout
- **CNAME**: Change domain configuration if needed

## Content Guidelines

### Language
- Contact section: Romanian
- Main content: Electrician in Timișoara
- Business context: Romanian electrical services

### Branding
- Business name: "ElectroTM" with red "TM" suffix
- Professional electrical services branding