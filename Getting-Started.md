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

<img src="https://github.com/user-attachments/assets/952cc1ee-ba93-438e-ad9d-c6ae1a784587" width="20%">


And inside of `TEMPLATE/journal`, we fill it with THIS data:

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
### Installing Obsitica (pre-release instructions)

<del>As we are still on a pre-release version of Obsitica, the only way to achieve it is to compile the plugin from the main code by cloning the repository from github, running `npm run build` and then moving the three files that make up the plugin into your hidden plugins folder on your computer.</dev> 

<del>Inside your vault, allow your operating system to view hidden files, then look for the folder inside of your vault named `.obsidian`, inside of this you will find `plugins` and inside of that you will create a folder called `obsitica` where you place the following three files generated with `npm run build` from the cloned repository: `manifest.json`, `main.js` and `styles.css`.</del>

[Download Version 0.8.6 (Pre-release)](https://github.com/dotMavriQ/Obsitica/releases/tag/0.8.6)

You can now download the pre-release version 0.8.6 of the plugin.
Simply download it, unzip it and move the contents of the file into `.obsidian` which has a folder called `plugins` ... we should now have a folder named `obsitica` with three files inside.  



### Enable and Manage Community Plugins in Obsidian

1. Open **Settings** by clicking the **gear icon ⚙️** in the left sidebar or pressing `Ctrl + ,` (Windows/Linux) or `Cmd + ,` (Mac).  
2. Go to **Community plugins**.  
3. Ensure **Restricted mode** is **off** to allow community plugins.  
4. Click **Browse** to find and install plugins.  
5. Click **Check for updates** to update installed plugins.  
6. Use **Search installed plugins** to find specific plugins.  
7. Manage installed plugins:
   - Toggle a plugin **on/off** using the switch.
   - Click the **gear icon ⚙️** to access plugin settings.
   - Click **➕** to add dependencies.
   - Click the **🗑️ (trash icon)** to uninstall a plugin.
   - Click the **🔄 (reload icon)** to refresh plugins.

Once you have refreshed you should be able to see the Obsitica plugin! 

Pull the slider to the right of it to activate it! 

<img src="https://github.com/user-attachments/assets/cb0cd5e1-40e9-4fe2-9499-d8b507ff8b15" width="40%">

And now, in your right sidebar... there it should be! (Here it is displayed next to the [Calendar Plugin](https://github.com/liamcain/obsidian-calendar-plugin), which I find to be ideal, personally)



