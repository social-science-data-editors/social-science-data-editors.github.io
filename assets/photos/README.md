# Adding photos

The photos in this folder appear on the website's Photos page. You can add one from your web browser, with nothing to install. All you need is a free GitHub account.

## Before you start

- **Ask the people in the photo** whether they are happy to be on a public website.
- **Remove the location from the photo.** Phones often store where a photo was taken, and anything you upload to GitHub is public right away. An easy way is to take a screenshot of the photo and use the screenshot.
- **Give the file a simple name**, with the year, month and place, and no spaces: for example, `2026-12-porto.jpg`.

## Step 1: Make your own copy of the website

You make your changes in your own copy, which GitHub calls a *fork*. Nothing you do there changes the real website.

1. Sign in to GitHub and go to the main page of this repository.
2. Click **Fork** (top right), then **Create fork**.

You are now looking at your copy: your user name is at the top left of the page. Your copy is public too.

*Already have a copy from last time?* Open it and click **Sync fork**, then **Update branch**, if GitHub offers it.

## Step 2: Upload the photo

1. In your copy, click the `assets` folder, then the `photos` folder.
2. Click **Add file** (top right), then **Upload files**.
3. Drag your photo onto the page and wait until its name appears.
4. Leave **Commit directly to the `master` branch** selected and click **Commit changes**. ("Commit" means "save".)

## Step 3: Write the caption

1. Go back to the main page of your copy. Click the `_data` folder, then the file `photos.yml`.
2. Click the pencil (**Edit this file**, top right).
3. Find the first line that starts with `- images:`. Paste this just above it, and replace the details with yours:

   ```yaml
   - images:
       - 2026-12-porto.jpg
     location: Porto, Portugal
     date: "December 14, 2026"
     event: "Name of the event"
     event_url: https://example.org/
     members:
       - First Person
       - Second Person
   ```

4. Check these points:
   - The file name is exactly the same as the photo you uploaded, including capital letters.
   - The spaces at the start of each line are unchanged. They matter.
   - If there was no event, delete the `event` and `event_url` lines. If there is no link, delete only `event_url`.
   - There is an empty line between your caption and the next one.
5. Click **Commit changes...**, leave **Commit directly to the `master` branch** selected, and click **Commit changes** again.

## Step 4: Send it to us

1. Go back to the main page of your copy. Click **Contribute**, then **Open pull request**. (A "pull request" asks us to add your changes to the real website.)
2. Write a short title, such as "Add photo from Porto", and click **Create pull request**.

That's it. One of us will look at it. You may then see a comment with a **Preview** link, where you can check how your photo looks. The photo appears on the website once we accept your pull request.

**Want to fix something?** Change the file in your copy in the same way. Your pull request updates by itself.

**Stuck on the caption?** Skip step 3 and write the names, place, date and event in the pull request's description instead. We will add the caption for you.

## If you use git and a coding agent

1. Create a branch from an up-to-date `master` (in a fork, if you cannot push to this repository), and put your photo in this folder.
2. Ask your agent to use the `add-photos` skill, or to follow [its instructions](../../.github/skills/add-photos/SKILL.md). It asks for the details, makes a web-sized copy without location data, and adds the caption.
3. Commit the web-sized copy and `_data/photos.yml`, but not your original, and open a pull request against `master`.
