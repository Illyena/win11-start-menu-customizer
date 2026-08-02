# Windows 11 Start Menu Category Customization

A simple trick to change an app's category in the **Windows 11 Start Menu → All → Category** using Registry Editor.

![Preview](assets/preview.png)

## Category IDs

| ID | Category |
|---:|---|
| `0` | No Category |
| `7` | Creativity |
| `8` | Social |
| `9` | System Apps |
| `13` | Appearance |
| `15` | Developer |
| `16` | Games |
| `17` | Music |

> These IDs were found on Windows 11. They may be different on other Windows versions or builds.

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
