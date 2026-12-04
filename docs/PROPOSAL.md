# Mayon Volcano Alert Log

**Team:** Moron, Villaflores, Vizcarra  
**Section:** 8-Rosal  
**Date:** December 2026

## 1. Project Title

Mayon Volcano Alert Log

## 2. Brief Description

The Mayon Volcano Alert Log is a Python program that helps users keep track of Mayon Volcano's alert levels and activity. Users can add, view, search, edit, and delete records to keep information organized. It also provides summaries and charts to show how alert levels change over time. All records are saved in a JSON file so they remain available even after closing the program.

## 3. Problem Statement

**Problem identified:** Keeping track of Mayon Volcano's activity can be difficult when information is scattered across different dates and sources. Our program aims to make recording and reviewing this information easier.

**Target users:** Students, teachers, and anyone interested in keeping track of Mayon Volcano's activity.

## 4. Outline of Features

| Feature | Description | Persistent Data Used |
|---|---|---|
| Add entry | Record a date, alert level, and observation. | Saves to JSON |
| View and search | Browse and filter recorded entries. | Loads saved entries |
| Edit and delete | Correct or remove existing entries. | Updates JSON |
| Summary and chart | Show days per alert level, highest level, and changes over time. | Computed from entries |

## 5. Data to Be Stored

| Field | Description | Purpose |
|---|---|---|
| Entry ID | Unique number for each record. | Find, edit, and delete |
| Date | Date of the observation. | Sort and filter |
| Alert Level | Alert level from 0 to 5. | Summaries and charts |
| Observation | Notes about volcanic activity. | Keep track of observations |

## 6. Wireframe

### A. Menu and Program Flow

```text
       MAYON VOLCANO ALERT LOG
                  |
              Main Menu
                  |
     +------------+------------+
     |            |            |
  Add Entry   View Entries   Summary
     |            |            |
  Enter Info   Search/Edit   View Chart
     |            |            |
     +------------+------------+
                  |
              Save to JSON
                  |
              Main Menu
                  |
                 Exit
```

### B. Expected Output Sketch

```text
================================
      MAYON VOLCANO ALERT LOG
================================
1. Add Entry
2. View Entries
3. Search Entries
4. Edit Entry
5. Delete Entry
6. Summary and Chart
7. Exit
================================
Enter choice: 2

          RECORDED ENTRIES
--------------------------------
ID: 001
Date: 2026-12-01
Alert Level: 2
Observation: Increased volcanic activity.

ID: 002
Date: 2026-12-03
Alert Level: 3
Observation: Elevated volcanic unrest.
--------------------------------
```

*Sample entries are for demonstration only.*

### C. Screen Descriptions

- **Main Menu:** Shows the available options and lets users navigate through the program.
- **Entry Management:** Allows users to add observations or search, edit, and delete existing records.
- **Summary and Statistics:** Shows recorded alert levels, the highest level, and a chart of changes over time.

## 7. Task Schedule

| Task | Assigned | Target Date | Status |
|---|---|---|---|
| Project planning | All members | Dec. 2026 | Completed |
| Data design | Moron | Dec. 2026 | In Progress |
| Wireframe creation | Villaflores | Dec. 2026 | In Progress |
| Documentation | Vizcarra | Dec. 2026 | In Progress |
| Feature development | All members | Dec. 2026 | Not Started |

## 8. Additional Notes

- Information will be based on official PHIVOLCS bulletins and advisories.
- Some fields and features may change during Q3 as the project develops.
- The charting tool will be decided during development.
- The program is for recording information and is not a replacement for official volcano warnings.
- This is just a proposal, but it can also serve purpose and may be looked more.
