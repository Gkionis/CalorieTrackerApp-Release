# Calorie Tracker

A simple, free calorie and macro tracker for Windows. No account, no ads, no internet needed: everything you enter stays on your PC.

## [Download the latest version](../../releases/latest)

![The Day tab, with the day's totals, the food list and the logged entries](screenshots/day.png)

## What it does

- **Log your day.** Pick a saved food, enter the amount, and see calories, protein, fat and carbs add up. Log something twice and the amounts are added together.
- **Your own foods.** Per 100 g, per 100 mL or per item (a slice, a burger, an egg), sorted into your own categories.
- **Analysis.** See which foods or categories your calories and protein come from, with a pie chart, for a week, month, year or all time.
- **Weekly balance.** Enter the calories you burn in a week and see your surplus or deficit.
- **Protein goal.** Set a daily goal and a minimum, and see how you did in a colour-coded calendar.
- **Most logged foods** by week, month or year, or of all time.
- **Your look.** Light, dim or dark, with 14 theme colours.
- **Three languages.** English, Français, Ελληνικά.

| Analysis | Protein goal |
|---|---|
| ![Pie chart and list of the foods that the calories come from](screenshots/analysis.png) | ![Calendar with days above, near and below the protein goal](screenshots/protein.png) |
| **Weekly balance** | **Foods** |
| ![Chart of weekly surplus and deficit](screenshots/weekly.png) | ![List of saved foods with a form to edit them](screenshots/foods.png) |

## Install

You need 64-bit Windows 10 or 11. There is nothing else to install.

1. Download the zip from the [latest release](../../releases/latest), under **Assets**. Ignore "Source code": it only contains this page.
2. Extract the **whole** zip to a folder, such as Documents.
3. Start **Calorie Tracker.exe** and add your first food in the **Foods** tab.

**Windows may warn you the first time**, because the app isn't signed by a registered publisher. If you trust it, choose **More info**, then **Run anyway**.

## Your data

- Everything is saved on your PC, in `%LOCALAPPDATA%\Calorie Tracker`. The app never sends it anywhere. It isn't encrypted.
- **Back up or move to another PC:** use **Export data** and **Import data** in the Settings tab.
- **Share your food list:** use **Export foods**. Importing that file adds the foods to someone's list and leaves their log alone. Both of you need V1.2 or newer.
- **Open it in Excel:** use **Export As CSV**.
- **Update:** replace the app's folder with the new version. Your data stays.
- **Start over:** use **Clear log** in the Settings tab. Your foods, goals and settings stay.
- **Remove:** use **Clear all data** in the Settings tab, then delete the app's folder.

## Good to know

The app does the sums for the numbers you enter. It doesn't give medical or dietary advice.

© 2026 Kharnifex. All rights reserved. Free for personal use, see [LICENSE.txt](LICENSE.txt). The download includes Python, which has its own licence.
