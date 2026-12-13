# WatchProbe

Small Android BLE explorer for working out how a smartwatch (Infinix GTWatch 5 Pro) talks.

## Build
1. Open this folder in Android Studio (Koala or newer), let it sync.
2. Run on your phone (USB debugging on).

## Use
1. Close the My Health app and switch off its link to the watch (force-stop it). Most watches accept one BLE connection at a time.
2. Open WatchProbe, grant the Bluetooth permissions, tap Scan.
3. Tap the watch in the list. The app connects, prints every service and characteristic, reads what it can, and subscribes to every notify/indicate characteristic.
4. Tap Share log and send the log back.

## Sending test packets
Put a characteristic UUID (from the dump) in the first box, hex bytes in the second, and press Send.
Only send to characteristics that have WRITE or WRITE_NR. Start with harmless ones, one at a time.

The log is also saved in the app's external files folder (the first log line shows the exact path).

## Prebuilt APK (no laptop needed)
GitHub Actions builds a debug APK on every push to `main` and publishes it here:

https://github.com/mahmoudkhairyy-cell/watchprobe/releases/download/latest/WatchProbe.apk

The project source also lives in `watchprobe-source.b64` (a base64 tar.gz of this folder, minus the README) so the workflow can unpack and build it without a local checkout.
