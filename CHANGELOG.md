# Changelog
## 1.0.0

* Stable: the configuration and the way devices appear in Matter stay as they are; a change that breaks either would be 2.0.0.
* Fixed: a button press or fast update broadcast in the two seconds after scanning restarted (which it does after every connection) was dropped. It's now passed on; a copy BlueZ replays from its cache is still recognised by its sequence number and ignored.
* A device whose Bluetooth properties can't be watched is now noted in the debug log instead of skipped without a trace.

## 0.3.2

* Fixed: the child bridge could crash and restart when a device dropped out of Bluetooth range right after being heard (`interface not found in proxy object: org.freedesktop.DBus.Properties`). The device is now picked up again the next time it's heard.

## 0.3.1

* Fixed: when a device answered a read without one of its values, the values after it could end up on the wrong readings (e.g. the battery level shown as the humidity). Values are now matched by each characteristic's HomeKit instance ID.

## 0.3.0

* **Controllable devices.** Plugs and switches, lights (on/off, brightness, colour temperature, colour), locks, blinds, windows and doors, fans and air purifiers, thermostats, air conditioners (heater/coolers), and valves and faucets become the matching Matter devices, and Matter controllers can control them.
* **They stay connected** (`keepConnected`, on by default): a command takes effect within about a second, and a change made at the device shows up the moment it happens. A dropped connection is reopened once the device is heard again. Turn it off for a battery-powered device: each command then connects first.
* A command the device refuses, or that doesn't finish within 15 seconds, is reported to the controller as failed, and logged.
* Values are addressed by each characteristic's HomeKit instance ID, so two services of the same kind (a power strip's outlets) are never mixed up. Characteristics protected by HomeKit's timed write (locks) get one.
* The log names what kind of accessory it found (`Found HomeKit Bluetooth light ...`).

## 0.2.5

* Fixed: on a system where D-Bus runs but the Bluetooth service doesn't, the child bridge could crash at startup instead of saying that Bluetooth isn't available. The D-Bus library reported BlueZ's quick "not there" answer as an unhandled error when it arrived before its own setup had finished. That also made CI fail now and then.

## 0.2.4

* **Homebridge 2.5.0** is supported and tested, including a restart: a temperature+humidity device keeps its Matter identity, so controllers see the same device.
* On Homebridge 2.5.0 and later, a device's first values and name are sent the moment it's registered, instead of 3 seconds later. Homebridge 2.4 keeps the wait it needs.

## 0.2.3

* The license is BSD-3-Clause instead of MIT, like the other plugins.

## 0.2.2

* The author link on npm points to [eikedreier.com](https://eikedreier.com/).

## 0.2.1

* **Fewer connections:** a poll is skipped when a read in the last 5 minutes (at most half the poll interval) already fetched the values, e.g. a retry that succeeded just before it. Saves battery, and on a weak connection a spare attempt that could fail.
* **Quieter log:** a single failed read that succeeds on the retry a minute later is only in the debug log. The warning comes once the retry fails too, and `Readings OK again` only follows such a warning.
* The debug log says how long a change-triggered read waits (`Change signalled; reading in 40s.`), and shows `RSSI unknown` instead of `RSSI 0 dBm` before BlueZ has measured the signal.

## 0.2.0

Stable release of the 0.2.0 betas. Coming from 0.1.1 (the previous `latest`), the main changes are:

* **More sensor types**: contact, leak, motion, occupancy, light, smoke, carbon monoxide, carbon dioxide and air quality (PM2.5, PM10, VOC, NO₂, ozone), each as the matching Matter device. A device with several kinds of sensors becomes one Matter device with parts.
* **Buttons** become Matter switches with single, double and long press.
* **Several sensors side by side**, each with its own pairing and Matter device; one that stops answering doesn't hold up the others.
* **Fast updates** (`fastUpdates`): changes arrive the moment they happen through HomeKit's encrypted broadcasts, without a connection.
* New per-device options: `removePairing` (give a device back to Apple Home without a factory reset), `temperatureOffset` and `humidityOffset`.
* New `bluetoothAdapter` to give the plugin its own adapter. **`bluetoothBinding` is removed**: Bluetooth always goes through BlueZ, and a leftover `"hci"` setting is ignored with a hint in the log.
* Sensors BlueZ still holds a connection to from a previous run are disconnected at startup.
* The maintained D-Bus library `@jellybrick/dbus-next` replaces dbus-next, which hasn't been released since 2022. Node.js 22, 24 and 26 are supported.
* Fixed: a retry or a read planned for a change no longer runs when another read has already fetched the values in the meantime. On a weak connection, that spare attempt could fail and start a new round of retries.

See the beta entries below for the details.

## 0.2.0-beta.3

**Beta.**

* **Maintained D-Bus library.** The plugin now uses `@jellybrick/dbus-next`, the maintained fork of dbus-next, which was last released in 2022. The fork fixes the subscription leak that used to stop Bluetooth after about half a day, so the plugin's own patch for it is gone.
* **Node.js 22, 24 and 26** are supported, the versions Homebridge 2.4 runs on. Node.js 20 is no longer listed.
* Fixed: after a failed read, a retry was still made a minute later even if the sensor had been read successfully in the meantime. On a weak connection that extra attempt could fail and start a new round of retries.

## 0.2.0-beta.2

**Beta.**

* **Buttons** (HomeKit stateless switches) become Matter switches, one per button, with single, double and long press. A press only exists the moment it happens, so fast updates are turned on by themselves for a device with buttons.
* **Status flags**: a sensor that reports it isn't working is shown as not responding until it works again; tampering is written to the log.

## 0.2.0-beta.1

**Beta.** More sensor types, several sensors side by side, and fast updates.

* New sensor types: **contact, leak, motion, occupancy, light, smoke, carbon monoxide (alarm and level), carbon dioxide, air quality with PM2.5, PM10, VOC, NO₂ and ozone**. Each becomes the matching Matter device; an air monitor's temperature and humidity go on its air quality device.
* A device with several kinds of sensors (e.g. motion plus light) becomes one Matter device with parts, instead of only its first reading being used. A service a device has twice (e.g. two temperature sensors) becomes its own part. A temperature/humidity sensor stays exactly as before.
* **Several sensors side by side**: each with its own pairing and Matter device, taking turns on the Bluetooth adapter. A sensor that is out of range or stops answering doesn't hold up the others; only that one is reported as not responding.
* **Fast updates** (`fastUpdates`, off by default): devices that support HomeKit's encrypted broadcast notifications send changes the moment they happen, without a connection. The plugin asks the device for its broadcast key once and applies each change as it's heard. Devices without support say so once and keep working as before.
* **Give a device back to Apple Home without a factory reset**: new `removePairing` per device. The plugin removes its pairing from the device, which keeps its DeviceID and can be paired with Apple Home (or this plugin) again.
* **Calibration**: new `temperatureOffset` and `humidityOffset` per device, added to what the sensor measures.
* **Choose the Bluetooth adapter**: new `bluetoothAdapter` (e.g. `hci1`), to give the plugin a USB dongle of its own instead of sharing the first adapter.
* A sensor BlueZ still holds a connection to from a previous run (after a crash) is disconnected at startup, so it advertises again instead of staying invisible until its battery is taken out.
* **Removed: `bluetoothBinding`.** Bluetooth always goes through BlueZ; raw HCI doesn't hold connections to HomeKit sensors reliably. A leftover `"hci"` setting is ignored with a hint in the log.
* Change-triggered reads for devices reporting events (contact, motion, occupancy, leak, smoke, CO, CO₂ alarm) now happen within 30 seconds instead of at most every 5 minutes.
* Characteristics that can't be read (event-only) are skipped instead of failing every read.
* Includes 0.1.1: a sensor that hasn't been heard for more than 25 seconds isn't connected to, neither for a read nor for setting up fast updates.

## 0.1.1

Same code as 0.1.1-beta.1, released after a test on real hardware: a sensor taken out of range was left alone until it was heard again, then read at once.

* A sensor that hasn't been heard for more than 25 seconds is no longer connected to blind. The read waits for the sensor's next advertisement and happens right then, without waiting for the next poll. Before, every attempt failed at once with `interface not found in proxy object: org.freedesktop.DBus.Properties`, mostly with the sensor at the edge of range.
* If that error still occurs, it's logged as "Bluetooth no longer knows the device (not heard for …)".
* The "reporting it as unreachable" warning now says when the sensor hasn't been heard for a while (out of range, out of battery, or too weak a signal).

## 0.1.1-beta.1

**Beta.**

* A sensor that hasn't been heard for more than 25 seconds is no longer connected to blind. BlueZ forgets a device it hasn't heard for about 30 seconds, and every attempt then failed at once (`interface not found in proxy object: org.freedesktop.DBus.Properties`), mostly with the sensor at the edge of range. The read now waits for the sensor's next advertisement and happens right then - without waiting for the next poll, and at the moment a connection is most likely to work.
* If that error still occurs, it's logged as "Bluetooth no longer knows the device (not heard for …)".
* The "reporting it as unreachable" warning now says when the sensor hasn't been heard for a while (out of range, out of battery, or too weak a signal).

## 0.1.0

First stable release. Same code as 0.1.0-beta.11, which ran for two days without a restart or manual intervention (a Qingping CGG1H, IKEA Dirigera, a Raspberry Pi 5 sharing its Bluetooth adapter with two other BLE plugins).

Coming from 0.1.0-beta.1 (the previous `latest`), the main changes are:

* Bluetooth no longer stops working after about half a day. A bug in the D-Bus library made BlueZ refuse new subscriptions after roughly 12 hours, and reads then failed until a restart.
* A device that can't be read is reported as **not responding** after `timeout` minutes and keeps its last values, instead of showing an unknown value (IKEA Dirigera displays that as 100 °C). Last values are also kept across restarts.
* Pairing keys are saved the moment pairing succeeds, a slow pairing no longer loses them, and a device that lost its pairing is only paired again after it keeps advertising "not paired" for 30 seconds (old keys kept as a backup).
* Timed-out connections, and a connection in progress at shutdown, are disconnected so the sensor keeps advertising.
* Value changes are picked up within minutes (the sensor's "something changed" signal), on top of polling every `pollInterval` minutes.
* New optional `matterId` to keep the same Matter device after a factory reset gives the sensor a new DeviceID.
* A sensor removed from the config keeps its Matter device for a day, so a typo doesn't delete it along with its room and automations.
* Clearer logs: the first read, recovery, and repeated failures are logged, with signal strength and when the device was last heard.

See the beta entries below for the details.

## 0.1.0-beta.11

**Beta.**

* Fixed a D-Bus leak that, roughly half a day after a start, made BlueZ refuse new signal subscriptions (`not allowed to add more match rules ... max_match_rules_per_connection=2048`). The D-Bus library the plugin uses (dbus-next) never removed a subscription again, so every Bluetooth device the scan saw added one for good. From then on the plugin couldn't follow any device it hadn't seen before, until a restart. This caused the failures that came back every night.
* A D-Bus error the connection survives is now logged once, then at most every 10 minutes with a count, instead of every time. It could otherwise fill the log with hundreds of lines an hour.
* Fixed a pairing that took longer than 90 seconds losing its keys for good. The plugin stopped waiting, but the pairing carried on and could still complete - leaving the device paired with keys nobody kept, fixable only by a factory reset. A slow pairing is now waited for up to 3 more minutes, and its keys are kept if it completes. The keys are also saved the moment pairing succeeds; if saving fails, the log says so and it's retried every minute.
* Fixed a timed-out connection staying open behind the plugin's back: the next connection (and the scan) started while it was still connected, and its late disconnect could cut the next read off. A timed-out connection is now disconnected, and the next one waits until it has ended.
* A connection in progress is now disconnected when Homebridge shuts down. BlueZ keeps the connection otherwise, and a connected sensor stops advertising until it's power-cycled.
* A device advertising "not paired" is now only paired again once it keeps doing so for 30 seconds, and the old pairing keys are kept in a backup file (`<DeviceID>.json.bak`) instead of being discarded.
* New optional `matterId` per device: after a factory reset (which gives the device a new DeviceID), put the old DeviceID there and the device stays the same in your Matter controller, with its room, name and automations.
* A Matter device whose sensor is removed from the config is now only removed after a day (with the first restart after that), and never while no valid device is configured at all. A typo or a half-saved config no longer deletes devices along with their automations.
* The plugin now refuses to start, with a clear message, if another plugin in the same Homebridge process already loaded hap-controller: its Bluetooth library can't be replaced then. Run the plugin as a child bridge.
* Fixed a new device showing 100 °C in IKEA Dirigera right after its first pairing. Without any reading yet, the Matter device was created with an unknown temperature, which Dirigera displays as the top of the range. On the very first setup, the Matter device is now created with the first successful read.
* Fixed a value change signalled while a read was running being ignored until the next poll (up to `pollInterval` minutes). It's now read afterwards, still at most once every 5 minutes.
* Fixed the Matter device keeping its old measurements when a device starts reporting different ones (e.g. after a firmware update). It's now re-registered with the new set.
* Fixed a listener leak in pausing the Bluetooth scan: when the scan was already stopped, every connection left one listener behind, until Node warned about `MaxListenersExceeded`.
* Connections queued back to back now share one scan pause, instead of restarting the scan between them.
* The device file (which also holds the pairing keys) is now only rewritten when the readings change, not on every read.
* Added a display name for the Homebridge plugin list.

## 0.1.0-beta.10

**Beta.**

* Changed how a device that can't be read is reported: after `timeout` minutes without a successful read, it's now marked as **not responding** (Matter "reachable") and keeps its last values, instead of having its values cleared. Some controllers display a cleared (unknown) temperature as the top of its range, e.g. 100 °C. The device responds again with the next successful read.
* The last readings are now kept across restarts, so a device starts with them instead of empty values. A device that isn't read at all after a restart (e.g. out of range) is marked as not responding after `timeout` as well.
* Fixed each failed connection taking 30 seconds and leaking a listener (`MaxListenersExceeded ... disconnect listeners`).
* Fixed a transient D-Bus error being reported as `Bluetooth via BlueZ (D-Bus) is not available`, after which reads timed out (`unknown peripheral ... connected!`) until a restart. Bluetooth is now only reported as unavailable if D-Bus fails while starting up.
* After five failed reads in a row, reads are retried every `pollInterval` minutes instead of every minute. The warning shown at that point also names any device available to pair as the likely new DeviceID, in case the device was factory-reset.
* Battery: a low battery now also sets Matter's "replacement needed", and the battery is reported as user-replaceable.
* Debug logging now shows the signal strength (RSSI) and when the device was last heard for every connection and read.

## 0.1.0-beta.9

**Beta.**

* Fixed the sensor becoming permanently unresponsive after a single failed connection (e.g. `le-connection-abort-by-local`) until the child bridge was restarted. The failed attempt left the Bluetooth library's connection state stuck in a way it never recovered from, so every later read timed out (and Node warned about `MaxListenersExceeded ... disconnect listeners`). The plugin now clears such a leftover state before each connection, so a failed connection costs one read and the next retry works.
* Failed reads after the first are now logged at debug level with their error, instead of not at all.

## 0.1.0-beta.8

**Beta.**

* Fixed Homebridge logging `Failed to update state ... is closed` (in red) on every restart: the plugin's first update arrived while Homebridge was still re-creating the Matter device ([homebridge/homebridge#4018](https://github.com/homebridge/homebridge/issues/4018)). The plugin now waits a moment after registering; readings arriving meanwhile are kept and sent right after, so the first reading isn't lost.

## 0.1.0-beta.7

**Beta.**

* The first successful read is now logged (`Receiving readings: 22.4 °C, 60.5 %, battery 86 %`), and so is recovery after failed reads (`Readings OK again after 2 failed attempts: …`). Previously a working sensor was silent unless debug logging was on, so a single failure couldn't be told apart from a permanent one.
* After five failed reads in a row, the log names likely causes: other Bluetooth plugins sharing the adapter, a stuck device, or the need for a separate adapter.

## 0.1.0-beta.6

**Beta.**

* Fixed connection attempts to devices that aren't there: whenever a scan starts, BlueZ re-reports every device in its cache with its last stored advertisement (e.g. a sensor without battery). Setup now waits until the device is actually heard advertising, and starts as soon as it is - without counting failures or backing off.
* Protected the pairing keys against those cached replays: an old "not paired" advertisement from BlueZ's cache is no longer mistaken for a factory reset (which would have deleted working keys). Only a live advertisement counts.

## 0.1.0-beta.5

**Beta.**

* Fixed pairing failing with `le-connection-abort-by-local`: BlueZ aborts connection attempts while a Bluetooth scan runs on the same adapter, so scanning is now paused during every connection (pairing, reading the structure, reading values) and resumed afterwards.

## 0.1.0-beta.4

**Beta.**

* Fixed installing failing on Node 24 (`@stoprocent/noble … node-gyp-build … Completion callback never invoked`): a dependency of the D-Bus library brought in node-gyp 7, which can't build on Node 24; the plugin now ships a current node-gyp.

## 0.1.0-beta.3

**Beta.**

* Changed Bluetooth access to BlueZ over D-Bus (noble 2) instead of raw HCI (noble 1, which hap-controller uses by default). On a Raspberry Pi, raw HCI could not hold a connection to a Qingping CGG1H at all (the sensor terminated every link, so pairing always timed out), while BlueZ connected every time. It also needs no root or raw-socket capabilities and doesn't conflict with the system's bluetooth service.
* Added **Bluetooth Access** (`bluetoothBinding`: `dbus` default, `hci` for the old behaviour).
* If BlueZ isn't reachable (e.g. no D-Bus in a container), the plugin now logs a clear error instead of crashing the child bridge.

## 0.1.0-beta.2

**Beta.**

* Fixed a failed pairing (or setup) not being retried until Homebridge restarted. It's now retried after 1, 2, 5, then every 10 minutes, and after three failures the log suggests restarting the device: a Bluetooth sensor can get stuck after a failed connection attempt (stops advertising and accepting connections) until its battery is taken out.
* Fixed errors from the Bluetooth library being logged as `undefined` (e.g. "Setup failed …: undefined" instead of "… Timeout").
* A configured device not seen within two minutes of startup is now reported. HomeKit gives a device a **new DeviceID when it's factory-reset**, so if an unconfigured device that's available to pair is around, the warning names it as the likely new DeviceID.

## 0.1.0-beta.1

**Beta** — first release.

* Pairs with HomeKit-over-Bluetooth temperature/humidity sensors (tested: Qingping CGG1H) and exposes each as one Matter device with temperature, humidity and battery.
* Lists nearby HomeKit Bluetooth devices with their DeviceID in the log.
* Reads on the device's own change signal (at most once every 5 minutes) and every `pollInterval` minutes; reports values as unavailable after `timeout`.
* Stores pairing keys, so pairing happens once; pairs again automatically if the device is factory-reset.
