---
# Location: _awards/YYYY-MM-DD-slug.md
# Auto-effect: appended to Person.award[] in homepage Person JSON-LD,
# rendered in AWARDS section on the homepage. (No standalone page — output: false.)

# --- Required ---
title: "Award Name"
date: YYYY-MM-DD
venue: "Conference / Organization"   # SHORT display name ("CBI 2026") — shown in the
                                    # AWARDS section. Same split as _talks.
type: award

# --- Optional ---
# conference_title: "CBI Society Annual Meeting 2026"   # Formal name. This, not venue,
#                               # is what Person.award[] cites. Omit only when the event
#                               # has no name longer than `venue` already is.
# image: /assets/img/awards/filename.png
# image_width: 2400            # REQUIRED with image: — intrinsic pixel size, else the
# image_height: 1800           # accordion photo has no reserved height (CLS).
# links:
#   - label: Award announcement
#     url: https://...
---
