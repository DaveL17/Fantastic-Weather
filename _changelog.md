#### Reminder: Support for the Dark Sky Weather API and this plugin have ended.

### v2025.2.19
- Adds `currentDayLiquid`, `currentDaySnow` and `currentDayIce` states to the Weather device, showing the
  precipitation so far today (from midnight in the location's timezone). The amounts come from weather models, and snow
  is snow depth rather than liquid water equivalent.
- Requests version 2 of the Pirate Weather API, which those states need. Precipitation types can now also be "ice" and
  "mixed", which were reported as "sleet" before. The forecast summary email shows "mixed" as "mixed precipitation".

### v2025.2.18
- Increases the text size of the alert count badge in the forecast summary email from 12px to 14px.
- Fixes the severe weather alert trigger, which looked for the selected device under an old field name
  (`listOfDevices`) and could not fire.
- Fixes the error shown when a second offline trigger is created for the same weather device, so that it's attached to
  the device field in the trigger dialog.
- Fixes the alert states when the weather data has an empty alerts list, which is now treated as no alerts.

### v2025.2.17 [released]
- Fixes the "Sign Up For a Key at Pirate Weather" button, which could open the old Dark Sky site. It now always opens
  the Pirate Weather sign-up page, and the hidden `launchParameters` field it used is removed.
- Renames "API Calls Today" to "API Calls This Month" in the plugin configuration dialog, because Pirate Weather
  reports the number of calls for the month.
- Updates the Dark Sky references in the plugin configuration dialog to Pirate Weather, including the Daily Limit
  tooltip's description of Dark Sky's plan limits.

### v2025.2.16
- Adds `temperatureHighTime` and `temperatureLowTime` states for each day of the Daily Forecast device, showing the
  time of day the forecast high and low occur in the location's timezone.
- Adds those times to the High and Low rows of the forecast summary email. The low is the overnight low (6:01 pm to
  6:00 am), so the email adds "tomorrow" when its time falls on the following day.

### v2025.2.15
- Fixes a bug where a forecast email send failure logged a masked "unable to convert python 
  exception" warning instead of the real error; the underlying exception is now logged with 
  its full traceback like the rest of the plugin's error handlers.
- Adds validation for the Daily Forecast email settings: the Configure dialog now requires a 
  recipient address and a valid Email+ device when forecast emails are enabled, and 
  email_forecast() now checks for a missing/invalid Email+ device or empty recipient at send 
  time and logs a clear, specific warning instead of relying on the exception path.

### v2025.2.14
- Restores the spacer div above the forecast summary email "Today" card that was dropped in 
  v2025.2.13, fixing the card crashing into the email subject line.
- Adds an optional "Site Name" field to the Daily Forecast device configuration; when set, its 
  value is displayed at the top of the forecast summary email.

### v2025.2.13 [released]
- Removes the day-name heading above the forecast summary email cards, renames the "Current 
  Conditions" card to "Today", and moves the forecast summary text into the "Today" card, above 
  the high/low temperature and other stat rows.

### v2025.2.12
- Changes the forecast summary email footer text from "Fantastic Weather Plugin" to 
  "Fantastic Weather for Indigo".

### v2025.2.11
- Simplifies the forecast summary email header: replaces the "Daily Weather Summary" heading and 
  "Fantastic Daily [day]" subheading with a single heading showing the day name, and renames the 
  "[day] Forecast" card title to "Today's Forecast".

### v2025.2.10
- Changes the "Current Conditions" card in the forecast summary email from a two-column 
  label/value layout to a single-column row (label on the first line, value on the second).

### v2025.2.9
- Fixes bug where the "Send Weather Emails" menu item raised a `KeyError` and silently failed 
  (no log output) when a device's location hadn't yet been fetched into `masterWeatherDict` in 
  the current poll cycle. `email_forecast()` now fetches the location's data on demand if needed.
- Raises the forecast-data-compile failure log from debug to warning so future failures are 
  visible in the Events log instead of silently swallowed.

### v2025.2.8
- Restyles the forecast summary email as dark-themed cards (Current Conditions, Alerts with a count badge, 
  daily and long-range forecast), forcing dark rendering via inline colors and color-scheme meta tags.

### v2025.2.7
- Wraps forecast email send in a try/except; logs a warning and returns early on failure (e.g. no network connection) 
  so the email-sent state and timestamp are not marked as successful.

### v2025.2.6
- Adds active weather alerts to the forecast summary email, placed between Visibility and the daily forecast.
  - Displays an "Alerts" heading; lists each alert as "Alert N: [title] — [description]" with the label top-aligned.
  - Shows "No active alerts." when no alerts are present.

### v2025.2.5
- Guards UV index bisect lookup against non-numeric values returned by the API.
- Strips whitespace from substituted forecast email address before sending.

### v2025.2.4
- Adds UV index and action category states.

### v2025.2.3 [released]
- Adds validation for satellite image downloader source and destination locations in device config UI.
  - Source: checks for non-empty value; validates URL structure (no network check) or confirms local file exists.
  - Destination: checks for non-empty value, valid image file extension, existing parent directory, and write
    permission.

### v2025.2.2
- Fixes bug where corrupted wind bearing data (`"--"`) caused a `ValueError` when parsing daily forecast device states.
- Code cleanup.

### v2025.2.1
- Fixes bug where `nextPoll` time was not updated correctly when a `ValueError` occurred during poll time parsing.
- Fixes bug where trigger device ID was compared as a string instead of an integer, causing offline triggers to never 
  fire.
- Fixes bug where poll timestamps were updated inside the per-device exception handler, preventing updates when any 
  device raised an error.
- Fixes bug where moon phase name logic could append multiple or incorrect entries to the state list.
- Fixes incorrect plugin prop key (`listOfDevices` → `list_of_devices`) in trigger handling.
- Improves return type annotations for `validateDeviceConfigUi` and `validateEventConfigUi`.
- Improves type hints for `ui_format_item_list_temperature` and `ui_format_rain` to accept `float` values.

### v2025.2.0
- Changes email summary to HTML format.

### v2025.1.2
- Changes email summary to HTML format.
- Adds menu item to force summary emails to be sent. 
- Code clean up.

### v2022.0.6 [released]
- Minor edit to Config UI dialog.
- Fixes minor bug that appended pressure units to UV index in forecast emails.

### v2022.0.5
- Improves handling of `precip_type` when payload returns `None`.

### v2022.0.4
- Updates `plugin_defaults.py` to remove reference to Dark Sky API lookup.
- Updates core API URL to reflect the new endpoint `https://api.pirateweather.net`.

### v2022.0.3
- Switches the plugin API to Pirate Weather.
- Adds foundation for API `3.1`.

**There will be no more updates of the plugin after v2022.0.3.**

### v2022.0.2
- Updates documentation to latest API sunset date of 2023-03-31.
- Adds `_to_do_list.md` and changes changelog to Markdown.
- Moves plugin environment logging to plugin menu item (log only on request).
- Fixes bug in construction of forecast email body text.

### v2022.0.1
- Updates plugin for Indigo 2022.1 and Python 3.
- Includes `pytz` module (to support Python 3).
- Standardizes Indigo method implementation.

### v1.0.18
- Fixes bug where email forecast can send "Not available" for the precipitation type.
- Addresses situation where Dark Sky does not provide the 'x-forecast-api-calls' payload key.

### v1.0.16, v1.0.17
- Bumps version number to force releases sync.

### v1.0.15
- Fixes bug in Write to File menu item.
- Logging refinements.

### v1.0.14
- Includes deprecation warning in startup logging.
- Improves macOS audit logic.
- Code refinements.

### v1.0.13
- Fixes bug in macOS audit logic.

### v1.0.12
- Implements Constants.py.
- Code refinements.

### v1.0.11
- Better trapping of errors raised by r.requests.raise_for_status().

### v1.0.10
- Removes traceback logging for requests timeout.

### v1.0.09
- Additional trap for satellite image retrieval timeout.

### v1.0.08
- Sync with server.

### v1.0.07
- Fixes critical bug in time formatting code.

### v1.0.06
- Code refinements.

### v1.0.05
- Further integrates DLFramework.

### v1.0.04
- Better integrates DLFramework.

### v1.0.03
- "Unable to reach..." error changed to warning.

### v1.0.02
- Changes level of "unable to reach" messages from errors to warnings until 15-minute interval reached.
- Adds states to display shortened Sunrise (sunRiseShort) and Sunset (sunSetShort).

### v1.0.01
- Takes plugin out of beta status.
- Rounds visibility in weather forecast email to the nearest quarter unit (i.e., 7.251 becomes 7.25, 7.38 becomes 7.50.)

### v0.5.04 (beta 13)
- Adds check to ensure minimum OS requirement is met.

### v0.5.03 (beta 13)
- Changes wind speed value in the wind string state to an integer.

### v0.5.02 (beta 13)
- Adds custom states to support moon phase image selection and text-based moon phase description.

### v0.5.01 (beta 13)
- Improvements to device configuration validation.
- Code refinements.

### v0.4.01 (beta 12)
- Removes all references to legacy version checking.

### v0.3.04 (beta 12)
- Adds new wind name conversion code. (Credit to forum user forestfield)

### v0.3.03 (beta 12)
- Adds new Short Day Name to Daily and Hourly Forecast devices.

### v0.3.02 (beta 12)
- Improved handling of bad url messages (Status Code 400).

### v0.3.01 (beta 12)
- Code refinements.

### v0.2.10 (beta 11)
- Ensures that the plugin is compatible with the Indigo server version.
- Standardizes SupportURL behavior across all plugin functions.

### v0.2.09 (beta 11)
- Synchronize self.pluginPrefs in closedPrefsConfigUi().

### v0.2.08 (beta 11)
- Audits kDefaultPluginPrefs

### v0.2.08 (beta 11)
- Changes "En/Disable all Fantastic Weather Devices" to "En/Disable all Plugin Devices".

### v0.2.07 (beta 11)
- Changes Python lists to tuples where possible to increase performance.

### v0.2.06 (beta 11)
- Increments version number.

### v0.2.05 (beta 11)
- Adds additional refresh frequencies of 2, 3, and 4 minutes.
- Deletes deprecated code.

### v0.2.04 (beta 11)
- Fixes bug in plugin initialization for new installs where a new device would not initialize properly.
- Migrates to the dateutil library from datetime for the majority of string to date operations.
- Code refinements.

### v0.2.03 (beta 11)
- Pretty prints severe weather alert text when written to the Indigo log.
- Improves robustness when connection problems occur.
- Removes plugin update notifications.
- Reduces plugin debug logging considerably.

### v0.2.02 (beta 10)
- Fixes KeyError bug when Fantastic Weather triggers are enabled.

### v0.2.01 (beta 10)
- Adds configuration option for hourly device UI display value. Options: Forecast high temperature `[current hour |
  next hour]`.
- Fixes a bug in getDeviceConfigUiValues: AttributeError: 'float' object has no attribute 'keys'.
- Fixes typo in trigger names for hourly devices.

### v0.1.08 (beta 8)
- Fixes bug for latitude/longitude where default values could not be overridden.
- Refinements to daily forecast email:
  - Adds long range forecast
  - Rounds total precipitation to 2 decimal places.
  - Refines data formatting.
  - Fixes bug for instances where email sent flag not reset on new day.
- Hides development fields for icon names in plugin configuration dialog.

### v0.1.07 (beta 7)
- Adds forecast precipitation total state to daily weather devices
- Adds timezone setting to astronomy, daily, hourly and weather forecast devices.
- Adds 'WindString' state to Weather devices 'East at 4.0 mph'.
- Adds temperatures to Indigo device state list for Daily and Hourly Weather devices (modified by temperature display
  units).
  - "Daily" reports daily High/Low (i.e., 72°/32°)
  - "Hourly" reports hourly High (i.e., 72°)

(Thanks for forum user Monstergerm for the suggestions and beta testing.)

### v0.1.06 (beta 6)
- Adds additional traps when Dark Sky API is offline.
- Fixes bug where alertCount state for weather devices was not resetting after severe weather alerts lifted.

### v0.1.05 (beta 5)
- Adds 'Epoch' state to Hourly forecast device.

### v0.1.04 (beta 4)
- Adds "Daily Summary" state to daily weather devices.
- Adds "Hourly Summary" state to hourly weather devices.
- Adds plugin configuration option for Long vs. Short wind names.
- Adds lat/long to Indigo UI Address field for most plugin devices.
- Fixes bug where global time setting didn't affect Hourly device state UI [h##_hour].

### v0.1.03 (beta 3)
- Renames menu items from "Dark Sky" to "Fantastic Weather".
- Updates support URLs to forum and wiki.
- Improves device config dialog UI.
- Fixed bug in setting of Weather Device dewpoint value.
- Fixes bug in icon naming convention.

### v0.1.02 (beta 2)
- Fixes missing precipitation type device state for hourly device

### v0.1.01 (beta 1)
- Initial release.
