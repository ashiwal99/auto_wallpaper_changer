# Wallpaper and Lock Screen Changer Documentation 🌟

Automate changing your Windows desktop wallpaper and lock screen background using Python 🐍 and PowerShell ⚡. This project fetches wallpapers from the Unsplash API, saves them locally, and applies them to Windows.

Each user supplies their own Unsplash API access key via an environment variable—no personal API keys are stored in or shared through this repository.

## Prerequisites 📋

* **Python 3.x** installed on Windows.
* **`requests` library** installed:
  ```bash
  pip install requests

```

* **Your own Unsplash API Access Key** (see [Getting & Setting Your Unsplash API Key](https://www.google.com/search?q=%23-getting--setting-your-unsplash-api-key)).
* **PowerShell execution policy** configured to allow local/signed scripts. Run PowerShell **as Administrator**:
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

```


Enter `Y` and press **Enter** to confirm.
* **Administrator privileges** if your PowerShell script writes to `HKEY_LOCAL_MACHINE` (`HKLM`) registry keys.

## Repository Files 📂

* `fetch_wallpaper.py`: Checks network connectivity, reads `unsplash_wall_changer`, selects a wallpaper query/color, and downloads the image into `downloads\wallpaper.jpg`.
* `set_wallpaper_lockscreen.ps1`: Applies the downloaded image to the desktop wallpaper and lock screen.
* `wallpaper_changer.bat` (or `run_wallpaper_script.bat`): Runs the Python and PowerShell steps together. Make sure the batch filename and paths in your setup match your actual files.

## Getting & Setting Your Unsplash API Key 🔑

1. Create an account on [Unsplash](https://unsplash.com/).
2. Open Unsplash Developers, go to **Your Apps** > **New Application**, create an app (for example, `Wallpaper Changer`), and copy your **Access Key**.
3. Set the **`unsplash_wall_changer`** environment variable on your machine instead of hardcoding your key in `fetch_wallpaper.py`:
* **PowerShell (current session only):**
```powershell
$env:unsplash_wall_changer="YOUR_ACCESS_KEY_HERE"

```


* **PowerShell (persistent for your user account):**
```powershell
[Environment]::SetEnvironmentVariable("unsplash_wall_changer", "YOUR_ACCESS_KEY_HERE", "User")

```


* **Command Prompt (persistent for your user account):**
```cmd
setx unsplash_wall_changer "YOUR_ACCESS_KEY_HERE"

```





> **Note:** After setting a persistent environment variable, reopen any open terminals, editors, or Task Scheduler sessions so they load the updated environment. Unsplash's free tier allows up to 50 requests per hour.

## Customizing Wallpapers 🎨

In `fetch_wallpaper.py`, you can customize how wallpapers are chosen:

* **Vibrant themes & colors:** Adjust `VIBRANT_QUERIES` and `VIBRANT_COLORS` to favor vivid subjects and colors (and remove any query terms you do not want, such as nature or landscapes).
* **Random wallpapers:** Set `search_query = ""` (or `None`) if you want to pull random landscape photos without a search keyword or color filter.
* **Curated collection:** Set `collection_id` to a specific Unsplash collection ID when using random photo mode.
* **Resolution / download size:** Adjust resolution filtering (`3840x2160` 4K with `1920x1080` fallback) or `pick_photo_url` (`full` vs. `regular`) in `fetch_wallpaper.py` to balance quality and download speed.

## Usage 🚀

1. Ensure `unsplash_wall_changer` is set in your environment and `requests` is installed.
2. Run your batch script (for example, `wallpaper_changer.bat`). Run **as Administrator** if the script modifies `HKLM` registry keys.
3. Confirm `downloads\wallpaper.jpg` is downloaded and your desktop / lock screen updates.

## Scheduling with Windows Task Scheduler ⏰

1. Press **Win + S**, open **Task Scheduler**, and select **Create Task**.
2. On the **General** tab:
* Enter a task name (for example, `Wallpaper Changer`).
* Check **Run with highest privileges** if the script writes to `HKLM` registry keys.


3. On the **Triggers** tab:
* Click **New**, choose **On a schedule**, and set your desired interval and start time.


4. On the **Actions** tab:
* Click **New** and keep **Action** set to **Start a program**.
* **Program/script:** Enter the full path to your `.bat` file (for example, `C:\Path\To\Your\Folder\wallpaper_changer.bat`).
* **Add arguments (optional):** Leave blank unless your script expects custom arguments.
* **Start in (optional):** Enter the folder containing your `.bat` file (for example, `C:\Path\To\Your\Folder`) so relative paths resolve properly.


5. Save the task, select it in Task Scheduler, click **Run**, and verify that **Last Run Result** is `(0x0)`.

## Registry Entries 🔧

Depending on how `set_wallpaper_lockscreen.ps1` is configured, it may update:

* **Desktop Wallpaper** (`HKEY_CURRENT_USER\Control Panel\Desktop`)
* `WallPaper`: Path to the wallpaper image file.
* `TileWallpaper`: `0` (disables tiling).


* **Lock Screen & CSP Personalization** (`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\PersonalizationCSP`)
* `LockScreenImagePath` / `LockScreenImageStatus` / `LockScreenImageUrl`
* `DesktopImagePath` / `DesktopImageStatus` / `DesktopImageUrl`



Writing to `HKEY_LOCAL_MACHINE` requires elevated permissions.

## Troubleshooting 🛠️

* **`ModuleNotFoundError: No module named 'requests'`:** Run `pip install requests` for the exact Python installation invoked by your `.bat` script.
* **Missing API key error:** Verify `unsplash_wall_changer` is defined in the target environment and restart open shells or Task Scheduler after adding it.
* **`Requested registry access is not allowed` on `HKLM`:** Run the terminal or batch script as Administrator, or enable **Run with highest privileges** in Task Scheduler.
* **PowerShell script blocked by execution policy:** Run `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` in an elevated PowerShell window.
* **Task Scheduler fails or cannot find files:** Confirm **Start in (optional)** is set to the script's directory and verify all file paths in the `.bat` and `.ps1` scripts.

## Future Enhancements & Notes 🌈

* Add multi-monitor wallpaper support and configurable wallpaper fit modes.
* Keep `downloads/` and any local secrets out of version control (`.gitignore`), and never commit API keys to the repository.
* Review Unsplash's API guidelines if you distribute the tool publicly, as Unsplash restricts wallpaper-focused applications.
