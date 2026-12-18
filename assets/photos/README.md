# Adding photos

The photos in this folder appear on the website's [Photos page](/photos/). To add one:

1. **Create a branch** from an up-to-date `master`:

   ```bash
   git switch master
   git pull
   git switch -c add-photo-place
   ```

2. **Add your photo** to this folder (`assets/photos/`). Make sure that the people in it are happy to be on a public website.

3. **Invoke the `add-photos` skill** in your coding agent, from the top folder of the repository. If your agent does not list the skill, point it to the file:

   > Follow `.github/skills/add-photos/SKILL.md` to add the new photo in `assets/photos/`.

   The agent will ask you who is in the photo, where and when it was taken, and whether there is an event to link to. It then makes a web-sized copy and adds the caption to `_data/photos.yml`.

4. **Create a pull request**: check the caption, commit the web-sized copy and `_data/photos.yml`, push your branch, and open a pull request against `master`. The photo appears on the website once the pull request is merged.

Your original file does not need to be committed. If you do commit it, it becomes public, including any location data stored in it.

No coding agent? Follow steps 2 and 3 of `.github/skills/add-photos/SKILL.md` by hand.
