# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a demonstration project for an Optician Order Management UI - a consumer-friendly interface for optical order management that showcases modern web technologies applied to traditional optician workflows. The project is implemented as a single-page HTML application with embedded CSS and JavaScript.

## Project Structure

```
Optician_UI/
├── index.html                           # Main application - single-page HTML with embedded CSS/JS
├── Context/
│   └── optician_ui_design_doc_v2.md    # Comprehensive design specifications
├── Marketing_Materials/                 # Industry reference materials (PDFs)
├── Stock photos/                        # Demo images for UI
│   ├── frame image.png                 # Product photography
│   ├── InsuranceBenefitexample.png     # Insurance reference
│   └── PAL marketing.png               # Progressive lens marketing
└── README.md                           # Project documentation
```

## Technical Architecture

### Frontend Implementation
- **Single HTML file** (`index.html`) containing the entire application
- **Embedded CSS** using modern features (CSS Grid, Flexbox, Custom Properties)
- **Vanilla JavaScript** for interactivity and state management
- **Component-based CSS** with logical organization
- **Progressive enhancement** with graceful degradation

### Key Features
- **Progressive selection system** with step-by-step lens configuration
- **Dual pricing display** (retail vs insurance copay)
- **Real-time pricing updates** as selections are made
- **Modal system** for order review and checkout
- **Responsive design** for multiple device types
- **Dynamic measurement collection** based on lens type selection

### Design Philosophy
- **Consumer-grade experience** similar to e-commerce sites
- **Progressive disclosure** - each step reveals when previous is complete
- **Context preservation** - maintain visibility of previous selections
- **Transparent pricing** with dual-column format
- **Professional styling** with modern typography and clean interface

## Development

### Running the Application
```bash
# Simply open the HTML file in any modern web browser
open index.html
# or
start index.html  # Windows
```

### No Build Process
This project requires no build tools, package managers, or compilation steps. It's a pure HTML/CSS/JavaScript application that runs directly in the browser.

### Browser Requirements
- Modern web browser with support for:
  - CSS Grid and Flexbox
  - CSS Custom Properties
  - ES6+ JavaScript features
  - HTML5 semantic elements

## Key Components

### State Management
The application uses vanilla JavaScript with object-based state management for:
- Multi-step selection process
- Pricing calculations
- Insurance benefit tracking
- Progressive disclosure logic

### Modal System
Custom modal implementation for:
- Order review with detailed itemization
- Checkout process with payment options
- Measurement collection tools
- Insurance document handling

### Responsive Design
- **Mobile-first approach** with progressive enhancement
- **Breakpoints** for tablet (768px-1024px) and mobile (<768px)
- **Flexible layouts** that adapt to different screen sizes

## Demo Data

The application includes realistic sample data for demonstration:
- **Patient**: Sarah Johnson (DOB: 03/15/1985)
- **Prescription**: Distance Rx with progressive add power
- **Insurance**: VSP Vision Care with member benefits
- **Frame**: Oliver Peoples Desmon in Tortoise ($454)
- **Doctor**: Dr. Michael Chen with specific recommendations

## Integration Points

The design anticipates future integrations with:
- Real-time insurance eligibility APIs
- Lab integration for automated order submission
- Practice management system synchronization
- Payment processing systems
- Eye-Ruler 2 measurement device

## File Modification Guidelines

When working with this codebase:
- **Edit `index.html`** for all application changes (HTML, CSS, and JavaScript are embedded)
- **Preserve the progressive disclosure logic** when adding new features
- **Maintain the dual-pricing column structure** for transparency
- **Follow the existing component-based CSS organization**
- **Test responsive behavior** across different screen sizes
- **Preserve the professional styling** and user experience patterns

## Important Notes

- This is a **demonstration project** showcasing optical industry UI/UX concepts
- The application simulates real-world optician workflows and insurance integrations
- No actual payment processing or insurance API calls are implemented
- Focus on the user experience design and progressive selection system when making modifications