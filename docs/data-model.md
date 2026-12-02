# Data model

A record has a unique ID, university, program, country, ISO calendar deadline, status, document checklist and notes. Backups are JSON arrays. Import validates every record before replacing any current data; duplicate IDs, impossible dates and unknown checklist values are rejected. A confirmation is required before replacement.

Deadline calculations use calendar dates in UTC to avoid daylight-saving transitions, while today's date comes from the user's local calendar. No server or account is involved. Backups are not encrypted; avoid storing sensitive information and keep a copy outside browser storage. Local storage is shared by pages of the same origin, not synced across devices.