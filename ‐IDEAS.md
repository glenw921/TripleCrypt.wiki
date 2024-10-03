* File storage and backup tracking...
  - Store files in IndexedDB blobs?
    . This is risky because all could be lost if browser cache is cleared, but it provides for temporary "saves" of edits.
    . If users backup every time they edit isn't this useless?
  - Prompt user to do backups, ask if they did the back up and where they put it. Track backup names, dates, and locations.
  - Remind users to make a new backup if they change any data. Tell them which backups are out of date.
  - All data related to back-up tracking should be encrypted.