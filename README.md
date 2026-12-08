# Room monitor (remote view)

Static page for viewing an ESP32 room monitor from anywhere. The page connects to a public MQTT relay
(HiveMQ) over secure WebSockets and shows what the ESP32 publishes. It contains no secrets: the
private part of the link (after `#k=`) is never sent to this site, and changing anything needs a password.

Source and firmware: the private `smart-room-monitor` project. This page is a copy of `web/index.html`.
