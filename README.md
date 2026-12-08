# GPA & CGPA Calculator

A small website that lets students calculate their semester GPA and their overall CGPA. Everything runs in the browser, so there is no server, no sign-up, and nothing is sent anywhere.

**Live site:** 

Made by Abdullah Ilyas.

## What it does

### GPA tab
- Add as many courses as you need with the **Add a course** button, and remove any of them with the × button.
- For each course, enter the course name (optional), the credit hours (required), and the grade.
- The course name field shows Course 1, Course 2, and so on as a placeholder, and renumbers itself if you remove a course.
- Click **Calculate GPA** to see your GPA, the number of courses, the total credit hours, and the total quality points.

### CGPA tab
- Add a row for each semester with the **Add a semester** button.
- For each semester, enter the total credit hours and the GPA you got in that semester.
- Click **Calculate CGPA** to see your overall CGPA.

### Other features
- Light and dark mode, switched with the button at the top. The page remembers your choice, and the first time it follows your device's setting.
- Works on phones and desktops.
- Clear error messages when something is missing or out of range. The field turns red so you can see which one.
- Both tabs have a **Reset** button.

## Grade points

| Grade | Points | Grade | Points |
|---|---|---|---|
| A+ | 4.00 | C+ | 2.33 |
| A | 4.00 | C | 2.00 |
| A− | 3.67 | C− | 1.67 |
| B+ | 3.33 | D+ | 1.33 |
| B | 3.00 | D | 1.00 |
| B− | 2.67 | F | 0.00 |

## How the calculation works

GPA is a weighted average, because a course with more credit hours should count more than a course with fewer.

**GPA**

```
GPA = sum of (grade points x credit hours) / sum of credit hours
```

Example: a 3-credit course with an A (4.0) and a 4-credit course with a B (3.0):

```
(3 x 4 + 4 x 3) / (3 + 4) = 24 / 7 = 3.43
```

**CGPA**

Each semester counts as one entry, and its GPA is weighted by that semester's credit hours:

```
CGPA = sum of (semester GPA x semester credit hours) / sum of credit hours
```

Example: 18 credit hours at a GPA of 3.50 and 15 credit hours at 3.00:

```
(18 x 3.50 + 15 x 3.00) / (18 + 15) = 108 / 33 = 3.27
```

The results are rounded to 2 decimal places only when they are shown. The calculation itself uses the full numbers.

## Input rules

- Credit hours are required for every course and must be greater than 0.
- In the CGPA tab, credit hours must be greater than 0, and the GPA must be between 0 and 4.
- If there are no rows, the calculator asks you to add one first.

## How the code works

The whole project is a single file, `gpa-calculator.html`, and it uses no libraries.

- **HTML** builds the structure: the tabs, input fields, dropdowns, and buttons.
- **CSS** handles the design. All colours are stored as variables, so switching between light and dark mode only changes those variables.
- **JavaScript** does the work:
  - the grade table is stored as a list, and the dropdown is generated from the same list, so the dropdown and the calculation always agree
  - adding a row creates a new set of input fields on the page
  - the calculate buttons read every row, check the values, add up the credit hours and quality points, and show the result

## How to run it

Download `gpa-calculator.html` and open it in any browser. No installation is needed.

## Limitations

- Some universities use a different grade scale or round differently. The grade table at the top of the script is the only place that needs to change.
- Nothing is saved between visits except the light or dark mode choice. Your courses and semesters are cleared when you refresh the page.

## What I learned

- A weighted average gives a fairer result than a plain average.
- One list can drive both the dropdown and the calculation, which avoids mistakes.
- CSS variables make a light and dark mode simple to build.
