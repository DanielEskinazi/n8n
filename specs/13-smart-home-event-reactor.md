# Smart Home Event Reactor

## Overview
Receives events from smart home systems (Home Assistant, IFTTT, SmartThings) and applies conditional automation logic that's too complex for native smart home rules — combining multiple conditions, time awareness, and external data.

## Trigger
- **Type:** Webhook (POST)
- **Source:** Home Assistant webhook automation, IFTTT webhook, SmartThings webhook
- **Payload example:**
```json
{
  "event": "motion_detected",
  "device": "front_door_camera",
  "location": "front_porch",
  "timestamp": "2026-03-19T22:45:00Z",
  "metadata": { "confidence": 0.92 }
}
```

## Supported Event Types
| Event | Source Device | Actions |
|-------|-------------|---------|
| `motion_detected` | Camera, motion sensor | Alert, snapshot, log |
| `door_opened` | Contact sensor | Alert if unexpected |
| `temperature_threshold` | Thermostat, sensor | Adjust HVAC, notify |
| `water_leak` | Leak sensor | Emergency alert, shut valve |
| `device_offline` | Any | Notify, log |
| `energy_spike` | Smart meter/plug | Alert, log |

## Workflow Steps
1. **Webhook Trigger** — receive smart home event
2. **Enrich with context** — Code node to fetch/compute:
   - Current time of day (morning, afternoon, evening, night)
   - Is anyone home? (check presence via Home Assistant API or phone location)
   - Is it a weekday or weekend?
   - Sunrise/sunset for the location (to determine "dark outside")
3. **Conditional logic** — Switch/IF nodes for complex rules:

   **Example rules:**
   - Motion at front door + after sunset + nobody home → high priority alert + camera snapshot + turn on porch light
   - Motion at front door + daytime + someone home → log only
   - Water leak detected → always emergency: push notification + SMS + trigger water shutoff valve
   - Temperature > 85°F + AC is off → turn on AC + notify
   - Device offline for > 1 hour → notify

4. **Execute actions** (via Home Assistant API or IFTTT):
   - Turn on/off lights
   - Lock/unlock doors
   - Adjust thermostat
   - Trigger camera snapshot
   - Activate/deactivate alarm
5. **Notify** — based on priority:
   - Low: log to sheet only
   - Medium: push notification via Pushover/Telegram
   - High: push notification + SMS via Twilio
   - Emergency: all channels + phone call via Twilio
6. **Log** — append event + action taken to Google Sheet for history and pattern analysis

## Credentials Required
- Home Assistant long-lived access token
- Pushover/Telegram bot token (push notifications)
- Twilio account (SMS/calls for emergencies)
- Google Sheets OAuth2 (logging)

## Error Handling
- If Home Assistant API is unreachable, send notification via backup channel (SMS)
- Emergency events (water leak) should never silently fail — use redundant notification channels
- Debounce: ignore repeated motion events from same sensor within 5 minutes

## Configuration Options
- Home Assistant instance URL
- Notification priority mapping per event type
- Presence detection method
- Location (for sunrise/sunset calculation)
- Debounce intervals per event type
- Quiet hours (no non-emergency notifications between 11 PM - 7 AM)
- Emergency contacts list
- Action rules (fully configurable condition → action mapping)
