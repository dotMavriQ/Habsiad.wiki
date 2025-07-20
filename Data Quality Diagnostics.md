### WHAT DOES IT DO?
**Data Quality Diagnostics** reads all of the journal-entries, runs a set of checks on each file and reports back the quality of the data contained inside of it. Use the table to gain insights into your journal data!

We can use Data Quality Diagnostics to determine whether or not we should go back and attempt to compliment information for a set date. The purpose is to ensure that we always log sufficient information for each day.

<img width="35%" height="35%" alt="image" src="https://github.com/user-attachments/assets/bee7c6b3-73ae-40c4-991a-93834b3dc72b" />

* ##### Date 
Tells you the date of the file, can be clicked to go directly to the entry at hand.

* #### ⭐
<img width="25%" height="25%" alt="image" src="https://github.com/user-attachments/assets/2bdc6b2d-29ad-4e84-ae48-41e4b75b11d6" />

A Day of import-marker. Public holiday? Concert day? Friends birthday? Day you got that job? Simply create "an h5" between the `{WEEKDAY}` and the `LIFE:` header. Save the file and update the Data Quality Diagnostics Tab. 
* #### 🔨 
Denotes whether or not it is a work day. If it's not a work day it's because the following has been stripped from the template for that day: 
```
## WORK:
###### Summary:

### Goals for Today:
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3
```
_Hidden feature: The smiley will be extra happy if it's a ⭐ as well as not a work day, otherwise it will just showcase the "relieved face", 😌._
* #### 🛠️ 
Will signal similar information if there are no work-headers and fields for said date. But if there are it will ensure that a 60 word summary of the work day exists, followed by the number of completed tasks for that work day.
* #### 🥗
Checks to see how many meals you've documented for that day. 


_Hidden feature: Will give you the calorie total if you have entered any Est.Calories and hover over the emoji_
* 📗
Checks to see that you have altered the mockup TODO's and cleared some. 

* 📘 
Counts the amount of bullet points for the `Reflections`.

* 📙
Checks to see that you have actually added Habits & Dailies for the date. Once positive, it will show a count of Habits and Dailies done that day.