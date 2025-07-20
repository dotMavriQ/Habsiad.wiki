# How to get started

## Requirements:
**In order to use Habsiad we need to do the following steps:**
* [Have Obsidian installed on your computer and/or phone](https://obsidian.md/)

**Needed to leverage integrated support with Habitica:**
* [Have an account on Habitica](https://habitica.com/register)
* [Find our Habitica User ID and Habitica Token API](https://habitica.fandom.com/wiki/API_Options)

Now we need to do some setting up inside of Obsidian to get the best possible experience:
* In your current vault, create a folder called `Journal`, `journal`, or `JOURNAL`, depending on your preference.
* now back to the root of the Vault, we create a folder named `TEMPLATES`
* inside of it we create a file called `journal`

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/d3db9e2d-eb44-4ffe-9f8e-b8bfcea9c5be" />

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/4269eafa-724f-4241-b13a-dffe68c20172">


And inside of `TEMPLATE/journal`, we fill it with THIS copy for now:

```markdown
---
3meals:
bed:
book:
trash:
walk:
workout:
steps:
weight:

---
# {WEEKDAY}
## WORK:
###### Summary:

### Goals for Today:
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3
## LIFE:

### FOOD:
| ⌚         | MEAL | EST.CALORIES |
| --------- | ---- | ------------ |
| Breakfast |      |              |
| Lunch     |      |              |
| Dinner    |      |              |
| Snacks    |      |              |
### TODO:
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

### Reflections:
- Thoughts or notes about personal life and well-being

```

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/aa07960a-7e6c-4866-bd4f-cb9d592f763a" /> 

Just to be on the safe side, I would recommend pasting all of this into `TEMPLATE/journal` with an external editor just in case a preconfigured setting makes the addition of the frontmatter (what Obsidian calls "properties") not execute properly after having been pasted. **The total contents of the file should be what we pasted from here at this point.**


**Ok, let's continue:**

1. Save the file in `TEMPLATE/journal`. 

2. Open **Settings** by clicking the **gear icon ⚙️** in the left sidebar or pressing `Ctrl + ,` (Windows/Linux) or `Cmd + ,` (Mac). Go to **Editor** and set **Properties in document** to **Hidden** for a cleaner view.  
   <img src="https://github.com/user-attachments/assets/48baaa68-7f5f-4424-b8b7-acee5dd145ed" width="40%">

3. In **Settings** → **Editor**, enable **Always focus new tabs**, set **Default view for new tabs** to **Editing view**, and **Default editing mode** to **Live Preview**.  
   <img src="https://github.com/user-attachments/assets/ae67f599-47b1-4b6e-b3f1-2c5a477bba32" width="50%">

4. In **Settings** → **Templates**, set **Template folder location** to `TEMPLATES`, **Date format** to `YYYY-MM-DD`, and **Time format** to `HH:mm`.

5. In **Settings** → **Daily notes**, set **Date format** to `YYYY-MM-DD`, **New file location** to `JOURNAL`, **Template file location** to `TEMPLATES/journal`, and disable **Open daily note on startup**.
6. Now, whenever you create a new daily entry, either through shortcut or with the aid of convenient plugins such as the [Calendar Plugin](https://github.com/liamcain/obsidian-calendar-plugin), you can see that a file is created and that it recieves the template from `TEMPLATE/journal`. So far, so good!
---
### As follows:
| Setting                | Value                |
|------------------------|----------------------|
| **Daily‑note folder**  | `JOURNAL`            |
| **Template file**      | `TEMPLATES/journal`  |
| **Autorun on startup** | `true`               |

## Editor
- **Properties in document:** hidden  
- **Auto‑update internal links:** enabled  
---

### Connecting Habitica to Habsiad
* Go into Obsidian settings
* Navigate to Community Plugins
* Navigate to Habsiad Settings

<img width="30%" height="30%" alt="image" src="https://github.com/user-attachments/assets/509424b1-c2f8-41fe-9663-9d4dd7c2ef06" />
* [Find our Habitica User ID and Habitica Token API](https://habitica.fandom.com/wiki/API_Options)
* Enter them into these fields
* Voila! You can now use the commands to "Sync in your Habits & Dailies" into a journal entry as well as sync TODO's 