# React-Wiki Purpose
This is a personal project with two goals: re-familiarize myself with .NET development and create a simple wiki platform that does not need a database backend.  I have discovered a need for a light-weight wiki application for my current team that can be stood up with very few resources.  Ideally, this could be hosted on an existing IIS server with access to a filesystem for storage.  While there are many more powerful products available both paid and open source, the hosting environment for this specific situation is limited to IIS hosting with not additional available resources.

The concept for this is loosely based on how craigslist operates.  Data is stored in files on the filesystem and retrieved in a simple manner.  This system is NOT designed for concurrent modification of the same wiki entry however there will be a simple system to notify an updater if changes have been made to the same wiki page that they are currently editing.  Last save wins.  

Wiki entries will be file-based as markdown files which will be converted into HTML for rendering.  Additionally, there will be proprietary header information at the top of each markdown file to track file status and edits.  

# Roadmap
## Initial Release 0.1
- setup basic layout of application
- create a new entry (text only - image uploads will be in a future release)
- create a wiki structure
- convert markdown to html for viewing
- delete entry
- update entry

## Release 0.2
- Add Authentication providers (Google, Microsoft, Username/password)

## Release 0.3
- Add image upload

## Release 0.4
- custom theming
