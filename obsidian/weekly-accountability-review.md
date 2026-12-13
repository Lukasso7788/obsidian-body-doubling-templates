---
type: weekly-review
week: "{{date:GGGG-[W]WW}}"
tags:
  - weekly-review
  - body-doubling
---

# Weekly Focus & Accountability Review — {{date:GGGG-[W]WW}}

## Completed focus sessions (Dataview)
```dataview
TABLE focus_minutes AS "Minutes", session_mode AS "Mode", completed AS "Done"
FROM #focus-session
WHERE date >= date(today) - dur(7 days)
SORT date DESC
```

## Reflection
- **Biggest win this week:**
- **Where did I stall or procrastinate most?**
- **Which session format worked best (solo, 1-on-1, or 24/7 group room)?**
- **3 priorities for next week:**
  1. 
  2. 
  3. 
