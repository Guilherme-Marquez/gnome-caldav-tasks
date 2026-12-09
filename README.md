# CalDAV Tasks GNOME Shell Extension

This extension was developed primarily for personal use and tested with EteSync running on localhost. Bugs are expected, and feedback or testing with other CalDAV servers is welcome!

<img width="1920" height="1200" alt="Screenshot From 2025-12-07 10-12-43" src="https://github.com/user-attachments/assets/23e7992f-cb24-4408-aa00-7468934e79f2" />

## Description

CalDAV Tasks adds a simple task manager to your GNOME Shell panel. It connects to your CalDAV server, lists your task calendars, and lets you view, add, complete, and delete tasks directly from the panel. You can filter tasks by calendar and see due dates if available.

## Logic Overview

- The extension connects to your CalDAV server using credentials you provide in the settings.
- It discovers available calendars by parsing the CalDAV server’s PROPFIND response (including XML namespace prefixes used by Nextcloud/Sabre).
- Only calendars that advertise `VTODO` support are listed; deleted/trash calendars are skipped.
- For each calendar, it queries for VTODO items (tasks) and displays them in a scrollable list.
- You can mark tasks as complete/incomplete, add new tasks, or delete them.
- Completed tasks can be hidden from the panel menu (enabled by default; toggle in the menu or preferences).
- iCalendar text is unfolded and unescaped for display (so `\,` becomes `,`, and folded long summaries are shown in full).

## Notes

- Developed for GNOME Shell 45+ (metadata currently lists 46, 48, and 50).
- Originally tested with EteSync (localhost); also tested with Nextcloud CalDAV.
- For Nextcloud, prefer a calendars home URL such as `https://example.com/remote.php/dav/calendars/<username>/`. If you enter only `/remote.php/dav`, the extension will try to discover `/calendars/<username>/` automatically.
- Bugs and incompatibilities with other CalDAV servers are possible.
- Contributions and testing with other servers are very welcome!

## How to Use

1. Install the extension.
2. Open the settings and enter your CalDAV server URL, username, and password.
3. Optionally enable/disable “Hide completed tasks” in settings (also available in the panel menu).
4. Use the panel menu to manage your tasks.

## Support

This project is a small personal effort, but any incentive will help keep me going!  
If you find it useful, consider [buying me a coffee](https://buymeacoffee.com/pmetis) ☕. Thank you!

## Contributing

If you test with another CalDAV server, please open an issue or pull request with your findings!
