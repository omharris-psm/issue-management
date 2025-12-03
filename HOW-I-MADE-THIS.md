# How I Made This: Issue Management Dashboard

## Project Overview
A single-file web prototype for Nike Product Integrity's Quality Issue Management system. Built for Manufacturing Engineering and Product Integrity teams to track, collaborate on, and resolve quality issues.

---

## Files Created

| File | Description |
|------|-------------|
| `index.html` | Complete single-file dashboard (HTML + CSS + JS) |
| `HOW-I-MADE-THIS.md` | This documentation file |

---

## Source Documents Referenced

The following documents were uploaded and analyzed to build this prototype:

1. **Issue Management Playbook SOP** (PDF)
   - Defined the 5-step process: Validation → Action Plan → RCA → Communication → Monitoring
   - Provided roles, responsibilities, and stakeholder mapping
   - Defined priority levels (Critical, High, Medium, Low)

2. **FY26 PI Issue Management Op Model** (PPTX)
   - Outlined the people and teams involved
   - Defined operational cadence and meetings
   - Mapped intake functions and geo stakeholders

3. **Quality Data Schema** (from previous project)
   - Provided data structure for issues, factories, products, defects, and audits

---

## Features Implemented

### Dashboard
- KPI cards (Open Issues, Critical, Avg Resolution, Active CAPAs, COPQ)
- Issue Pipeline showing 5-step process with counts
- Recent Issues table with priority badges and status

### Issue Management
- All Issues list view with filtering
- New Issue Intake form with required fields:
  - Product info (Category, Style#, Colorway#, PO#, Factory, Season)
  - Issue details (Type, Location, Priority, Description)
  - File attachments

### CAPA Tracking
- Corrective & Preventive Action cards
- Progress bars with completion percentage
- Risk status indicators (On Track / At Risk)
- Linked to parent issues

### Traceability
- Product defect history view
- Factory and order information
- Timeline of defects with dates

### Collaboration Hub
- Outlook integration placeholder (email tracking)
- Internal messaging placeholder (Nike employee communication)
- Stakeholder map with engagement status

### Audit Trail
- Timeline view of all actions
- Color-coded by action type (success, info, danger)
- Timestamps and actor information

### Analytics
- Monthly trend chart placeholder
- Key metrics summary (Issues Received, Closed, Avg Days)

---

## Technical Details

### Stack
- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Flexbox, Grid
- **Vanilla JavaScript** - Panel navigation

### Design System
- **Font:** Barlow & Barlow Condensed (Google Fonts)
- **Colors:** Nike black (#111), white, greys, orange accent (#fa5400)
- **Priority Colors:** Critical (red), High (orange), Medium (yellow), Low (green)
- **Status Colors:** Validation, Action Plan, RCA, Comms, Monitoring (color-coded)

### File Size
- Single file, self-contained (~25KB)
- No external dependencies except Google Fonts
- Works offline after initial font load

---

## How to Deploy to GitHub Pages

1. Create new repository at github.com/new
2. Upload `index.html` to the root
3. Go to Settings → Pages
4. Set Source: Deploy from branch (main, root)
5. Save and wait 1-2 minutes
6. Access at: `https://USERNAME.github.io/REPO-NAME/`

---

## Steps I Took

1. **Analyzed source documents** - Extracted process steps, roles, data fields, and priority definitions from the Issue Management Playbook and Op Model
2. **Designed data model** - Mapped issues, CAPAs, stakeholders, and communications
3. **Built UI structure** - Created sidebar navigation with panel-based content areas
4. **Styled with Nike brand** - Used Barlow fonts, black/white palette, orange accents
5. **Added interactivity** - JavaScript for panel switching and navigation
6. **Tested locally** - Opened in browser to verify layout and functionality
7. **Fixed issues** - Debugged modal overlay blocking content
8. **Documented** - Created this HOW-I-MADE-THIS file

---

## Future Enhancements (Planned)

- [ ] Real Outlook API integration for email sync
- [ ] Backend API for persistent data storage
- [ ] User authentication for role-based views
- [ ] Chart.js integration for analytics visualizations
- [ ] Export to PDF/Excel functionality
- [ ] Automated alerts and notifications
- [ ] Mobile responsive design improvements

---

## Created
**Date:** December 3, 2024  
**Tool:** Cursor AI Assistant  
**Author:** Nike Product Integrity Team

