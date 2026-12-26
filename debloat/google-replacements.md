# Samsung to Google swap plan (Galaxy Watch4 SM-R860, One UI Watch 8, Wear OS 6)

Package names below are candidates from older One UI Watch builds. Verify each against
`watch.py dump` before putting it in a .pkgs file. Install the Google app first, make it the
default, then disable the Samsung one.

| Samsung | Google replacement | Notes |
|---|---|---|
| Bixby (`com.samsung.android.bixby.*`) | Google Assistant / Gemini | Set in Settings > Apps > Assistant. |
| Samsung Wallet / Pay (`com.samsung.android.samsungpay.gear`) | Google Wallet | Pay with Google Wallet needs NFC; works on Watch4. |
| Samsung Messages (`com.samsung.android.messaging`) | Google Messages | |
| Samsung Calendar / Reminder | Google Calendar, Keep / Tasks | |
| Samsung Music / media | YouTube Music | |
| Samsung keyboard | Gboard | Never disable until Gboard is the active IME. |
| Samsung Health (`com.samsung.android.wear.shealth`) | **No true replacement** | See below. |

## Samsung Health vs Fitbit / Google Health

The Fitbit app for Wear OS only installs on Pixel Watch (and Fitbit hardware). It is not available
for the Galaxy Watch4, so Fitbit cannot replace Samsung Health here. Options:
- Keep Samsung Health + `com.samsung.android.service.health` + `com.samsung.android.shealthmonitor`
  (sensors: heart rate, sleep, steps). Disabling them kills the sensor data.
- Use Google Fit or Health Connect apps from the Play Store for activity data, with Samsung Health
  still running as the sensor layer. Health Connect can sync Samsung Health data to Google apps on
  the phone.

## Watch face look

Pixel Watch style comes from the launcher/watch face (`home/`, `design/`), not from disabling apps.
