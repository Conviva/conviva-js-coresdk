# Changelog

## 4.9.1 (30/DEC/2026)
### IPv4/IPv6 detection now off by default
- The two IPv4/IPv6 detection global sessions (c3.IPV4IPV6GlobalSession, sent to the <key>.ipv4 /
  <key>.ipv6 Conviva hosts) are no longer created unless the app turns them on:
      options[Conviva.Constants.IPV4_IPV6_DETECTION] = true;   // "ipv4Ipv6Detection", default false
- Only boolean true enables detection. Passing false or omitting the option keeps detection off silently.
  Invalid values keep detection off and log one warning in the debug build.
  When on, the sessions behave as in 4.9.0.
- Integrations that build Conviva.Client themselves and call Conviva.Analytics.configureExistingClient
  no longer send these sessions and cannot turn them on.

## 4.9.0 (16/SEP/2026)

### Live Latency and Is At Live Edge (CWS 2.9)
- Protocol version raised from 2.8 to 2.9.
- Two new playback metric keys, reported through the existing reportPlaybackMetric API. They are
  independent: neither call requires, orders itself against, or gates the other.
      videoAnalytics.reportPlaybackMetric(Conviva.Constants.Playback.LIVE_LATENCY, 8200);
      videoAnalytics.reportPlaybackMetric(Conviva.Constants.Playback.IS_AT_LIVE_EDGE, true);

#### Constants.Playback.LIVE_LATENCY - wire key "lat" in HB.
- A single positive integer: milliseconds behind the live edge, computed and pushed by the
  application as wall clock now minus the programDateTime of the fragment on screen.
- Carried on a CwsDataSamplesEvent inside evs. It never appears at heartbeat top level: a sample
  describes one measured instant, so restating it in a later heartbeat would assert a moment nobody
  measured. When heartbeats are lost the backend sees a gap rather than a stale value.
- Each accepted call emits exactly one sample. Values are not de-duplicated, because an unchanged
  value is evidence the viewer is still that far behind, and no value is stored between calls.
- Report it every 5 seconds whenever the number is valid, at the live edge or deep in the DVR
  window. It is not restricted to live-edge viewing; distinguishing the two is IS_AT_LIVE_EDGE's job.
- Zero, negative and non-integer values are discarded with a debug log. Under the expected
  wall-clock-minus-programDateTime derivation zero latency is not achievable, so a zero indicates a
  broken derivation rather than a viewer at the edge.
- Reporting stops by not calling. There is no "off" call, no sentinel and no flag.

#### Constants.Playback.IS_AT_LIVE_EDGE - wire key "ule"
- A single boolean: whether the viewer is tracking the live edge, by the application's definition,
  as opposed to having deliberately time-shifted. Only true and false are accepted; anything else is
  discarded with a debug log rather than coerced.
- Stateful and Carried in new/old on a CwsStateChangeEvent, and restated at heartbeat top level once known, so a lost transition event is recoverable.
- Emitted only on a change. Repeating the current value is a successful no-op.
- The default is Unknown, and Unknown is expressed by the absence of "ule" rather than by a sentinel.
  It is not a reportable value, so a session that never calls stays Unknown for its whole life.
  Report IS_AT_LIVE_EDGE once at the start of every live session and then on every transition.

#### Common to both
- Live content only. On a session known to be VOD the value is rejected and an error is logged once
  per session, per metric. While the stream type is still unresolved the value is accepted.
- Discarded during a client-side ad break, since the player has left the live stream. Reported
  normally under server-side ad insertion, where the player never leaves it - so both split across a
  client-side break and are continuous across a server-side one. A client-side break does not clear
  the last known IS_AT_LIVE_EDGE flag.
- Reporting either key through the ad analytics object is a documented no-op.

## 4.8.0 (20/MAY/2025)

- Fixes issue of ES5 compatibility.

## 4.7.18 (06/MAY/2025)

- Suppots new device category for Amazon.

## 4.7.17 (17/APR/2025)

- Fixed type declaration for ConvivaMetadata to be compatible with latest Typescript checks.

## 4.7.16 (28/MAR/2025)

- Internal updates and improvements.

## 4.7.14 (14/MAR/2024)

- Added required checks for document & related APIs before using them.

## 4.7.13 (06/FEB/2024)

- Supports setting proxy URL as gatewayURL endpoint to bypass ad blockers blocking traffic to Conviva.

## 4.7.12 (22/OCT/2024)

- Enhances collection by sending urgent heartbeats with a random jitter between 200ms - 5000ms, on following events:
  - First PLAYING state for Content Sessions
  - FATAL Errors for Content Sessions

## 4.7.11 (30/SEP/2024)

- Added required attributes in Video events broadcasted to Conviva ECO Sensor SDKs to consume. For non ECO users, there is no impact.

## 4.7.9 (7/AUG/2024)

- Introduces a new device category called LINUX and 2 new device type called VEHICLE and OTHER.
- Fixes issue of broadcasting multiple video end events to Conviva App Insights SDKs to consume. For non App Insights users, there is no impact.

## 4.7.8 (15/JUL/2024)

- clientId is generated on sensor to avoid race conditions where client Id is not retained across sessions. Fixes issuewhere this race condition causesVSF to be reported as EBVS .

## 4.7.7 (5/JUL/2024)

- Fixes issue of Conviva Core Ver version mismatch reported in cws protocol heartbeat in the 4.7.6 build .

## 4.7.6 (2/MAY/2024)

- Fixes issue of tslint error while setting options in setPlayer api.

## 4.7.5 (15/APR/2024)

- Fixes application crash in non-browser environment

## 4.7.4 (24/JAN/2024)

- Includes code stability changes.
- Fixes an issue that causes multiple console errors while publishing of Video attempt event and session end event.

## 4.7.2 (12/JUL/2023)

- Fixes the issue of reporting the ad duration on the content session, when same player instance is used for both ad and content.

## 4.7.1 (19/APR/2023)

- Fixes crash issue in react native app

## 4.7.0 (5/APR/2023)

- Added Api to report Audio language, Subtitle Language and Closed Caption Language .
- Fixes crash issue in react native

## 4.6.1 (3/MAR/2023)

- Added api to report Average bitrate.
- Fixes crash issue in playlist scenarios when switching to next video.

## 4.5.13 (27/DEC/2022)

- Supports broadcasting video events to Conviva App Insights SDKs to consume. For non App Insights users, there is no impact.

## 4.5.10 (11/NOV/2022)

- Hides CUSTOMER_KEY from Conviva gatewayURLs when a custom gatewayURL is set for both test and production accounts.

## 4.5.9 (18/FEB/2023)

- Hotfix on top of 4.5.8
- Enhances collection by sending urgent heartbeats on following events:
  - First PLAYING state for Content Sessions
  - FATAL/WARNING Errors for Content/Ad Sessions

## 4.5.8 (07/JUNE/2022)

- Performance improvements for logging data using Conviva APIs on Youview Devices

## 4.5.7 (11/FEB/2022)

- Internal code enhancements

## 4.5.4 (21/DEC/2021)

- Fixes auto collection of CDN Server IP for devices(such as WebMAF) where XMLHttpRequest is of type "Object"

## 4.5.1 (10/DEC/2021)

- Introduces new API VideoAnalytics.setAdAnalytics() for the delegation of SSAI Ad Metrics from Video Analytics to Ad Analytics instance
- Fixes the issue with missing null check of the canvas.getContext() for the applications with content type application/xhtml+xml
- Fixes the issue with releasing of Conviva Modules if VideoAnalytics.release() is invoked without VideoAnalytics.reportPlaybackRequested()

## 4.4.3 (30/SEP/2021)

- Added npm and yarn Support.

## 4.4.1 (23/SEP/2021)

- Autocollects UTM parameters from the URL.

## 4.2.6 (28/JUN/2021)

- Fixes the issue of compatibility with the Google DAI Ad Module after the size reduction due to minification.
- Fixes the ignoring of PauseJoin when false play state is reported prior to Preroll Ad impacting VST metric.
- Fixes the issue of dropped frames count from earlier session reported to current session when VideoAnalytics.release() is not invoked.

## 4.2.1 (27/APR/2021)

- Fixes the issue of ignoring the content session errors during Ad Breaks

## 4.2.0 (30/MAR/2021)

- Supports pooling of errors reported before playback starts and reports it after monitoring starts .

## 4.1.2 (30/DEC/2020)

- Introduces new minification logic to reduce the Conviva JavaScript SDK to ~105KB. From this release onwards Conviva releases 2 SDK files - conviva-core-sdk.debug.js for the development with complete Conviva logs and conviva-core-sdk.js for the production environments with minimal Conviva logs. Few unused API’s are deprecated which were accounting to increase of size.
- Introduces new versioning of Major.Minor.Patch<b>L</b>(Eg.. 4.1.2<b>L</b>) for the legacy Conviva JavaScript SDK Integrations to be able to differentiate from the Simplified Integrations.
- Introduces new declaration file conviva-core-sdk.d.ts for Conviva JavaScript SDK api’s to support TypeScript application.

## 4.0.20 (30/DEC/2020)

- Hot fix on top of 4.0.19 for the resolving the delay in session creation for the STB's.

## 4.0.19 (25/SEP/2020)

- Added Constants.APPLICATION_VERSION for reporting the application version.
- Fixed few null checks in corner cases.

## 4.0.18 (25/SEP/2020)

- Added api to report Screen Resolution.
- Added api to report Dropped frames.

## 4.0.15 (30/JUL/2020)

- Introduces USER_WAIT_STARTED and USER_WAIT_ENDED player events for the Ad Sessions to accommodate the slate metrics.
- Changes the implementation of the Ad Analytics to support handling of slate sessions.

## 4.0.14 (23/JUN/2020)

- Changed the implementation of the Signal Strength to allow positive values for platforms such as Tizen.

## 4.0.13 (29/MAY/2020)

- Introduces additional argument to setPlayer API to accept additional parameters specific to player or module.

## 4.0.12 (29/MAY/2020)

- Fixes issue of unable to set the custom tags with keys “applicationName”, “streamUrl” and “viewerId”.

## 4.0.10 (07/MAY/2020)

- Uses 2.151.0.xxxxx series versioning for older integrations that uses Core SDK version 4.x+.
- Collects log messages for simplified API integrations.

## 4.0.8 (09/APR/2020)

- Introduces setAdListener API to support Ad SDKs module integrations.

## 4.0.7 (31/MAR/2020)

- Supports auto detection of CDN server IP for Akamai.
- Fixes issue of missing checks for access to “navigator”, “document” and “javaEnabled()”.

## 4.0.3 (14/FEB/2020)

- Introduces a major upgrade to the SDK architecture that simplifies and accelerates Conviva integration.
- Introduces Analytics, VideoAnalytics, and AdAnalytics to simplify the integration of the SDK.

## 2.151.0.37023 (27/JAN/2020)

- Supports data collection and data compliance as per General Data Protection Regulation (GDPR), and California Consumer Privacy Act (CCPA).
- Introduces setUniqueIdentifier() API for setting user identifiers for data collection.
- Introduces setUserPreferenceForDataCollection() API for setting user preferences to opt-out of user data collection.
- Introduces setUserPreferenceForDataDeletion() API for setting user preferences to delete previously collected user data.

## 2.151.0.37016 (13/DEC/2019)

- Collects additional metadata related to browser and devices to improve device identification and classification accuracy. For example: Resolution, DPI, and more.

## 2.151.0.36995 (22/AUG/2019)

- Introduces setCDNServerIP() API to support setting of CDN Edge Server's IP address.
- Introduces a new device category called KAIOS_DEVICE.

## 2.151.0.36981 (18/MAR/2019)

- Fixes issue of JS SDK backward compatibility by removing the usage of Object.values() and Array.prototype.includes().
- Fixes JS SDK loading issue when using WebPack, where root window was replaced by "undefined".

## 2.151.0.36976 (05/FEB/2019)

- Introduces the mandatory implementation of getDeviceCategory, a new MetadataInterface API used to set the device category, for example ANDROID_DEVICE or ROKU. This API accepts only the device categories listed under DeviceCategory.
- Updates the metadata field syntax for APIs getOperatingSystemName and getOperatingSystemVersion.
- Removes "UNKNOWN" device type from DeviceType enum.

## 2.146.0.36444 (31/AUG/2018)

- Deprecates defaultbitratekbps, used with ContentMetadata object during session creation. Please refer to Set Bitrate section of the integration page.
- Fixes an issue when application did not load Conviva through require js, if Conviva object was not available when application uses require js.
- Fixes an issue where resolution, buffer length and frame rate were sent as part of a hearbeat even when value was zero.
- Fixes an issue where Player state change is triggered even if the current state is same as old one.
- Fixes an issue in which bitrate change event was not sent when old bitrate was less than or equal to -1.
- Fixes an issue when content length was not set properly as part of cwsStateChangeEvent.

## 2.141.0.35966 (04/JUN/2018)

- Enables updateContentMetadata API to be used during the entire lifetime of the session.
- Deprecates updateContentMetadata API from PlayerStateManager. Client still supports updateContentMetadata API.

## 2.139.0.35500 (20/APR/2018)

- Supports Ad Experience, part of Ad Insights.
- Supports customer specific gatewayUrl using customer's CUSTOMER_KEY.
- Removes detection and collection of SSID.
- Improves handling of tags when updating content metadata.

## 2.137.0.35314 (09/FEB/2018)

- Introduces new logic where values set by user with Client API updateContentMetadata() take higher precedence over the PlayerStateManager APIs, for encoded frame rate, duration and streamUrl.
- Introduces new interface ClientMeasureInterface for accurate measuring of Play Head Time, Buffer Length, Signal Strength and Rendered Frame Rate.
- Introduces getPlayerAttached and isPlayerAttached APIs.
- Reduces core JS SDK library download size by providing API docs as a separate download file.

### 2.124.0.33189 (29/MAY/2017)

- Fixes bugs related to mutable metadata for the Encoded Frame Rate, streamUrl, and Resource.

## 2.121.0.32789 (24/MAR/2017)

- Updates tutorial documentation, correcting a previously erroneous description of the PlayerStateManager class.

## 2.121.0.32738 (03/MAR/2017)

- Supports reporting Network metrics, Video resolution.
- Supports updating content metadata mid-session.

## 2.119.0.32091 (29/DEC/2016)

- Supports reporting video seek events.
