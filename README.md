# DataWedge Android Sample

Minimal, dependency-light Android sample showing how to receive barcode scans
from **Zebra DataWedge** via broadcast intents and how to create/configure a
DataWedge profile programmatically with the DataWedge Intent API.

By [Ivan Munaò](https://www.ivanmunao.com) — Industrial Auto-ID & Enterprise
Mobility Engineer, Torino, Italy (Piemonte, Liguria, Valle d'Aosta).

## What it demonstrates

- Registering a dynamic `BroadcastReceiver` for DataWedge scan intents
  (exported receiver on Android 13+, with the correct flag handling).
- Reading the standard DataWedge extras:
  `com.symbol.datawedge.data_string`,
  `com.symbol.datawedge.label_type`,
  `com.symbol.datawedge.source`.
- Creating a DataWedge profile (`CREATE_PROFILE`) and configuring it
  (`SET_CONFIG`) so scans are delivered to this app as broadcast intents —
  no manual DataWedge setup required on the device.
- Triggering a soft scan (`SOFT_SCAN_TRIGGER`) from the UI.
- A pure-Kotlin `ScanParser` (symbology normalisation, GS1 element-string
  splitting for common AIs) with JVM unit tests — no device needed to test it.

## Requirements

- A Zebra Android device with DataWedge (e.g. TC21/TC26, TC53/TC58, MC33,
  TC501) **or** any Android device to explore the UI/parser (scans simply
  won't arrive without DataWedge).
- Android Studio / JDK 17 to build. `minSdk 26`, `targetSdk 34`.

## Build & run

```bash
# generate the Gradle wrapper once (not committed in this sample)
gradle wrapper --gradle-version 8.7
./gradlew assembleDebug
./gradlew testDebugUnitTest   # ScanParser unit tests
```

Install the APK, open the app, tap **Create DataWedge profile**, then scan a
barcode with the hardware trigger (or tap **Soft scan**). The decoded data,
symbology and source appear on screen and in Logcat (`DataWedgeSample` tag).

## How the profile is configured

On first tap the app sends two intents to DataWedge:

1. `com.symbol.datawedge.api.CREATE_PROFILE` with profile name
   `IvanMunaoDataWedgeSample`.
2. `com.symbol.datawedge.api.SET_CONFIG` enabling the barcode input plugin,
   disabling keystroke output, and enabling intent output as **broadcast**
   to action `com.ivanmunao.datawedge.SCAN`, category
   `android.intent.category.DEFAULT`, associated with this app's package.

See `DataWedgeManager.kt` for the exact `Bundle` structure — it mirrors
Zebra's documented Intent API, so it ports directly to production apps.

## Project structure

```
app/src/main/java/com/ivanmunao/datawedge/
  MainActivity.kt       UI + receiver registration
  DataWedgeManager.kt   profile creation / soft scan intents
  ScanParser.kt         pure-Kotlin parsing (unit-tested)
app/src/test/.../ScanParserTest.kt
```

## Notes

- No proprietary code, customer data or credentials are included.
- DataWedge is a Zebra Technologies product; this sample is an independent
  educational example, not affiliated with or endorsed by Zebra.

## License

MIT — see [LICENSE](LICENSE). More guides on barcode, RFID and Android
terminals at [ivanmunao.com](https://www.ivanmunao.com).
