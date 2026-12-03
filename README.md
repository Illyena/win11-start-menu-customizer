# Windows 11 Start Menu Category Customization

A simple trick to change an app's category in the **Windows 11 Start Menu → All → Category** using Registry Editor.

![Preview](assets/preview.png)

## Category IDs

| ID | Category |
|---:|---|
| `0` | No Category |
| `1` | Accessibility |
| `2` | Productivity |
| `3` | Entertainment.Games |
| `4` | Lifestyle.Travel |
| `5` | Productivity |
| `6` | Creativity [Files] |
| `7` | Creativity [Capture] |
| `8` | Social |
| `9` | Utilities & Tools |
| `10` | Kids & Family |
| `11` | Lifestyle.Medical |
| `12` | Lifestyle.Health & Fitness |
| `13` | Productivity |
| `14` | Information & Reading |
| `15` | Developer Tools|
| `16` | Entertainment |
| `17` | Entertainment.Music |
| `18` | Lifestyle.Personal Finance |
| `19` | Education |
| `20` | Bussiness |
| `21` | Information & Reading |
| `22` | Creativity [Photo Editing] |
| `23` | Creativity [Video Editing] |
| `24` | Information & Reading |
| `25` | Information & Reading |
| `26` | Entertainment.Sports |
| `27` | Lifestyle |
| `28` | Lifestyle.Shopping |
| `29` | Lifestyle.Food & Dining |
| `30` | Creativity |
| `31` | Information & Reading |

> These IDs were found on ```Windows 11 ver 26H2 (OS Build 26300.9974)```. They may be different on other Windows versions or builds.

## How to Change an App's Category

### 1. Open Registry Editor

Press:

```text
Win + R
```

Type:

```text
regedit
```

Press **Enter**.

### 2. Go to `TileProperties`

Open this path:

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Start\TileProperties
```

### 3. Find the App

Inside `TileProperties`, you'll see several keys for different apps.

Find the key for the app you want to change.

Inside it, look for:

```text
Category
```

It should look something like:

```text
Category    REG_DWORD    0
```

### 4. Change the Category

Double-click `Category`.

Select **Decimal**, then enter the category ID you want.

For example:

```text
15
```

`15` = **Developer**

Click **OK**.

### 5. Restart Windows Explorer

Open Task Manager:

```text
Ctrl + Shift + Esc
```

Find **Windows Explorer**, right-click it, and select **Restart**.

Now open:

```text
Start Menu → All → Category
```

The app should now appear in the new category.

## Example

Let's say an app is currently in:

```text
Other
```

and you want to move it to:

```text
Developer Tools
```

Change:

```text
Category = 0
```

to:

```text
Category = 15
```

Then restart Windows Explorer.

Done.

## Backup First

Before changing anything in the Registry, it's a good idea to make a backup.

In Registry Editor:

1. Right-click `TileProperties`.
2. Click **Export**.
3. Save the `.reg` file somewhere safe.

If something goes wrong, you can import the backup again.

## Notes

- This uses Windows Registry, so be careful when editing it.
- Don't delete keys you don't recognize.
- Category IDs may change between Windows builds.
- A Windows Update might reset your changes.
- If the change doesn't show up immediately, restart Windows Explorer or restart Windows.

## Registry Path

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Start\TileProperties
```

That's it. Have fun customizing your Start Menu.
