---
name: add-photos
description: "Use when: adding, changing, reordering, or removing photos on the SSDE website's /photos/ page. Covers what to ask the user (names, location, date, event), preparing the image file, and the _data/photos.yml entry."
---

# Adding Photos to the Photos Page

`photos.html` shows every entry in `_data/photos.yml`, in file order, with arrows to move back and forward. Adding a photo takes an image in `assets/photos/` and an entry in `_data/photos.yml`; `photos.html` does not need to change.

## 1. Ask the user

Look at each photo first, then ask the user, for each one, about whatever they have not already told you:

- **Names**: which members are in the photo, in what order (e.g., left to right)? Should anyone who is not a member be listed?
- **Location**: city and country.
- **Date**: the day, or the month and year.
- **Event**: was it at an event? If so, its name and a link, if there is one.
- **Anything else**: anything to add or correct, and whether the people pictured are happy to have the photo on a public website.

Never identify people from their faces. Text in the photo (name plates, slides) and the photo's metadata can suggest answers, but have the user confirm them. File names and camera clocks are often wrong about dates. If you search for an event link, check that it is for the right event and year.

Do not guess. If the user does not know an optional detail, leave it out.

## 2. Prepare the image

Save a web-sized copy in `assets/photos/`, named `YYYY-MM-place.jpg` (add a suffix if that name is taken):

```bash
magick "original.jpg" -auto-orient -resize '1600x1600>' -strip -quality 85 assets/photos/YYYY-MM-place.jpg
```

- `-strip` removes metadata, which can include GPS coordinates.
- File names must not start with `_`: Jekyll does not publish those files.
- Do not commit or delete the original unless the user asks: anything committed is public in the repository, including its metadata.

## 3. Add the entry

Add it to `_data/photos.yml`, keeping the newest photo first:

```yaml
- images:                           # file names in assets/photos/, one or more
    - 2025-06-barcelona.jpg
  location: Barcelona, Spain
  date: "June 12, 2025"             # optional; shown exactly as written
  event: Name of the event          # optional
  event_url: https://example.org/   # optional; needs event
  members:                          # people in the photo
    - First Person
    - Second Person
  note: With other presenters       # optional; shown after the names
```

Several pictures from the same event go in one entry, under `images`; they are shown together with one caption.

Put values that contain `: ` or ` #` in quotes. Spell members' names as in `_data/members.csv`.

## 4. Check

Build the site if Jekyll is available. Check that the photo loads on `/photos/`, the caption is right, the event link works, and the arrows reach every photo.
