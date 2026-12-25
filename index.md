# Pebble Launcher Privacy Policy

Last updated: 25 December 2026

Pebble Launcher ("the app") is an Android home screen launcher. This policy explains what data the app reads, why it reads it, and where that data goes.

Pebble Launcher has no accounts, no ads, and no analytics or crash-reporting services. The app does not sell or share personal data.

## Data the app reads on your device

All of the data below stays on your device unless this policy says otherwise.

| Data | Why the app reads it | Stored by the app? |
|---|---|---|
| Installed app list (broad app visibility) | A launcher must list, search, and open all installed apps. It also finds installed icon packs. | The app stores your layout choices (dock, folders, hidden apps) in its private settings. The app list itself is not sent anywhere. |
| Contacts (name and phone number) | Spotlight search lets you find and call a contact. | No. Contacts are read only when you search. |
| Calendar events (title, time, location) | The Calendar widget shows your upcoming events. | Only a local cache for the widget. Events are not sent anywhere. |
| Approximate location | The Weather widget needs coordinates to show the weather for your city. | Only the last weather result is cached locally. |
| App usage statistics | The App Habits widget shows screen time, launch counts, and a focus streak. | Only local totals for the widget. |
| Notifications (title, text, active media info) | Badge counts on app icons, the media pill, and the ongoing-notification card. | No. Notification content is not stored or sent anywhere. |
| Screen-gesture actions (AccessibilityService) | Lets you lock the screen, open Recent Apps, expand notifications, or expand Quick Settings from a gesture you trigger. The service does not read screen content and does not act on its own. | No. |
| Wallpapers, layout, and settings | Saves your home screen setup. | Locally, in private app storage. |
| Error logs | Helps you diagnose app errors. Logs stay in the app's private folder and are deleted after 3 days. | Locally only. |

## Network connections

The app uses the internet only for these features:

- **Weather widget**: sends the forecast coordinates (from your approximate location or from the city you type) to [Open-Meteo](https://open-meteo.com/) (`api.open-meteo.com` and `geocoding-api.open-meteo.com`).
- **Currency converter**: sends a request to [open.er-api.com](https://open.er-api.com/) to get exchange rates. No personal data is sent.
- **Automatic wallpapers (NexWall)**: sends your chosen category and search text to `nexwall.kodnextech.com` and downloads the wallpaper image you select. If you enter a NexWall API key, the key is stored in the app's private settings on your device and sent only to that service.
- **Wallpaper saving**: wallpapers you save go to your device's Pictures collection. This is local only.
- **Web and Play Store search**: opens your browser or the Play Store app with your search text. This is handled by that app, not Pebble Launcher.

The app does not send contacts, calendar events, usage statistics, notifications, or error logs to any server.

## Permissions and how to manage them

You can deny or revoke any permission at any time:

- Android Settings > Apps > Pebble Launcher > Permissions: Contacts, Calendar, Location.
- Android Settings > Apps > Pebble Launcher > Special app access: Notification access, Usage access, Modify system settings.
- Android Settings > Accessibility > Pebble Launcher: Accessibility service.
- You can remove broad app visibility only by uninstalling the app. The launcher needs it to list installed apps.

## Data retention and deletion

Pebble Launcher has no account. All data stays on your device. Uninstalling the app deletes all app data. Error logs are removed after 3 days.

## Children

Pebble Launcher is not directed to children under 13 and does not knowingly collect data from children.

## Changes

If this policy changes, the new version will be published at this location with a new "Last updated" date.

## Contact

For privacy questions, contact: mindnever97@gmail.com