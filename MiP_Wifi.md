# Class `MiP_Wifi`

Manages MiP's wifi capability.

## Members & Functions

| Type | Signature | Description |
|:---|:---|:---|
| `variable` | `MiP & m_mipNone` |  |
| `variable` | `char m_ssid[32]` |  |
| `variable` | `char m_password[64]` |  |
| `variable` | `char m_hostname[63]` |  |
| `friend` | `class MiPNone` |  |
| `function` | `MiP_Wifi(MiP &mip)` | Constructs the wifi manager. |
| `function` | `uint8_t begin(const char *ssid, const char *password, const char *hostname)` | Wraps WiFi.begin(). Connects to a wireless access point and loads the MPU:D1 mini with OTA programming support. |
| `function` | `uint8_t connect()` | Wraps WiFi.connect(). While attempting to connect, MiP's eyes light up in a Knight Rider-style back-and-forth animation. |
| `function` | `void enableAirplaneMode()` | Turns off WiFi and Bluetooth. If MiP is in app mode, which requires Bluetooth, MiP is switched to its default gesture mode. |
| `function` | `uint8_t disableAirplaneMode()` | Turns the WiFi radio on and attempts to connect to the last access point to which MiP was connected. |
| `function` | `void clear()` |  |
