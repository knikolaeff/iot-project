# Bedroom CO₂ Meter

A USB-powered bedroom meter and companion mobile app designed to show the current carbon dioxide (CO₂) concentration and how it changed overnight.

## Business context

Opening a bedroom window in the morning can bring the CO₂ concentration down before anyone checks the meter. An overnight record preserves what happened while the resident was asleep. It also lets them compare nights, for example to see whether CO₂ followed a different pattern when they left the bedroom door ajar.

The meter is designed for renters and homeowners. Its shelf display shows the current concentration in parts per million (ppm). The iOS and Android app shows when the concentration peaked, how long it stayed elevated and where readings are missing. The proposed business model is a one-time purchase that includes the meter and access to its reading history.

People exhale CO₂, so its concentration over time can give an indication of ventilation in an occupied room. The hardware design calls for an infrared CO₂ sensor, such as the Sensirion SCD30. Placement matters because direct breath or air from an open window can distort the reading.

## Use cases

| Use case                   | Trigger                                                                                              | Interaction and outcome                                                                                                                                                                         |
| -------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Check the room before bed  | The resident glances at the shelf.                                                                   | The meter displays its latest CO₂ reading in ppm. While Wi-Fi is down, it continues measuring and updating its own display.                                                                     |
| Review last night          | The resident opens the app in the morning.                                                           | They choose the night that just ended and see the readings across midnight, the peak value and its time. Missing intervals appear as gaps.                                                      |
| Compare two nights         | The resident has tried a different ventilation routine.                                              | They select two nights. The chart plots both on the same ppm scale and aligns them by time of night so the resident can compare both the height and duration of a rise.                         |
| Dim the meter at bedtime   | The display is too bright in a dark room.                                                            | The resident presses the button on the meter. The display dims immediately, even offline, and sampling continues once per minute.                                                               |
| Recover overnight readings | Wi-Fi returns after an outage.                                                                       | The meter uploads its buffered samples. The app fills the gap using the original measurement times.                                                                                             |
| Refresh the reading        | The resident opens the app between scheduled uploads.                                                | Tapping **Refresh** asks the meter to send its latest local measurement immediately. The app shows the measurement time. If the request expires, the last reading keeps its original timestamp. |
| Boost bedroom ventilation  | The resident enables an optional Home Assistant routine for a compatible fresh-air ventilation unit. | Home Assistant polls the current reading. Sustained high readings trigger boost mode. Once readings settle below a lower threshold, the routine restores normal ventilation.                    |

## User stories and acceptance criteria

The following criteria use a night that begins at 22:00 and ends at 07:00 the following morning in the bedroom’s local time. Once per minute, the meter records its ID, the measurement time in UTC and the CO₂ concentration in ppm. The example readings are synthetic.

| User story                                                                                                                                              | Acceptance criterion                                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| As a resident, I want to read the CO₂ level on the meter so that I can check the room without opening an app.                                           | With Wi-Fi disconnected, the local display continues updating once per minute for two consecutive readings.                                                                                                                                  |
| As a resident, I want an overnight chart so that I can see a rise I slept through.                                                                      | Given readings of 650 ppm at 22:00, 1,350 ppm at 03:00 and 720 ppm at 07:00, the morning summary includes all three in time order and identifies 1,350 ppm at 03:00 as the highest recorded value.                                                 |
| As a resident, I want missing readings to be visible so that I can judge how complete the history is.                                                   | If the latest measurement is more than three minutes old, the app marks it as stale and shows when it was taken. On the chart, a gap longer than three minutes breaks the line. A night with no samples shows “No readings”. |
| As a resident, I want to compare two nights so that I can decide whether to repeat a change to my evening routine.                                      | Selecting two dates produces two labelled series with a shared time and ppm scale. A missing interval on one night leaves the other series visible.                                                                                                |
| As a resident, I want to dim the display at bedtime so that I can leave the meter running in a dark room.                                               | With Wi-Fi disabled, pressing the dim button changes the display brightness immediately. The next sample still arrives on the meter one minute later.                                                                                         |
| As a resident, I want my overnight chart to fill in after a Wi-Fi outage so that I can review the full night.                                           | After ten offline samples, reconnecting adds all ten at their original timestamps. Replaying the same samples leaves one point per measurement on the chart.                                                                                       |
| As a resident, I want to refresh the meter from my phone so I can check the room before the next upload.                                                | An online meter replies with the request ID, CO₂ value, and measurement time. An offline request times out. Normal one-minute reporting continues.                                                                                                 |
| As a resident with smart ventilation, I want it to boost automatically during a sustained CO₂ rise so I can leave the bedroom controls alone overnight. | With the boost threshold set to 1,200 ppm, five minutes of readings above it trigger boost once. Readings below 900 ppm for five minutes restore normal mode. Missing or stale readings reset the timer.                                                           |

**Optional smart-home integration.** Home Assistant can poll the status endpoint once per minute and use the CO₂ value and measurement time to control a compatible fresh-air ventilation unit. The resident chooses the thresholds. A lower threshold for returning to normal mode prevents repeated switching when readings hover near the boost threshold.

**Usability criterion.** Given two overnight charts, a resident can identify which night had the higher peak, when it occurred and whether either night has missing readings. All three answers can be checked against the stored measurements.

## C4 architecture

### Level 1 · System context

The resident reads and dims the meter locally and uses the mobile app to review the night. Home Assistant is an external system that can use the readings to control a compatible fresh-air ventilation unit. [System context diagram (PNG)](docs/architecture/system-context.png)

![](docs/architecture/system-context.png)

### Level 2 · Containers

In the proposed architecture, the meter sends one reading per minute through Azure IoT Hub. The monitoring backend, hosted in Azure Functions, stores the samples in Azure Table Storage. The mobile app retrieves status and history through the backend’s REST API. Home Assistant can poll the same status endpoint and use the measurement timestamp to check freshness.

When the resident taps **Refresh**, the mobile app requests the latest reading. The API assigns a request ID and forwards the request to the meter through IoT Hub. The meter sends back its latest local reading with its original measurement time and the same request ID. This lets the app distinguish the reply from a scheduled upload, even when both carry the same CO₂ value. [Container diagram (PNG)](docs/architecture/containers.png)

A Python simulator models the meter’s sampling, offline buffering and local display.

![](docs/architecture/containers.png)
