Alerts allow you to be notified when an important event has occurred. The system adds an Alarm entry in the event log and sends an email that the alert has been triggered. Like any other event, the alarm is also shown as a dotted vertical line in the system plot.

Each configured alert also creates a channel showing whether its condition is currently met: `1` when active and `0` otherwise. This makes ongoing conditions visible in WebUI live data and plots.

The IO.conf line for an alert uses the following syntax: `Alert; Name; condition; [rateMinutes]; [command]; [level:alert|error|info]`

- Name: the name is the first the user will see in the message when the alert triggers, so choose a name that helps to easily identify the situation for the user.
- Condition: the alert triggers when this condition is met. The condition must use the following syntax: `field comparison value`:
  - field: this can be any "channel" in the plot for the system. Some examples are: a temperature, a pressure or a configured math expression
  - comparison:
    - `=` equals
    - `!=` not equals
    - `>` greater than
    - `<` less than
    - `>=` greater than or equals
    - `<=` less than or equals
  - value: this is a numeric value.
- rateMinutes: optionally sets how many minutes before the alert can be triggered again. Defaults to 30 minutes.
- command: an optional command to run when the alert is triggered. It is possible to add multiple commands by separating them with `|`, e.g. `command1 | command2`.
- level: optionally selects `alert` (default), `error`, or `info`. Only `alert` sends an email.

Examples:

```text
Alert; HeaterOverheated; Heater1 > 500
Alert; HeaterOverheated; Heater1 > 500; emergencyshutdown
Alert; HeaterOverheated; Heater1 > 500; oven off; level:error
```

The channel name is the alert name followed by its level, e.g. `HeaterOverheated_alert` or `HeaterOverheated_error`. It must not conflict with an existing channel. Alert and error channels can also appear as ongoing indicators in WebUI when configured for display.

## When do alerts trigger again and relation to Rate minutes

The current alert design considers that it is enough to notify once when the alert triggers. With this in mind, the alert only triggers when the condition is first met. The alert does not trigger again while the condition keeps being fulfilled.

When the condition stops being met we assume the situation has been resolved. If the condition is met again later, this is considered a new event and the alert triggers again. However, this could result in the alert triggering hundreds of times in a short time if a sensor value keeps crossing the boundary of the alert condition. This is where rate minutes come into play so that the system waits some time before the next trigger. By default the system waits 30 minutes, but this can be either too short or too long depending on the nature of the alert being configured.

Rate limiting applies to event notifications and commands, not to the channel value. The channel continues to reflect the current condition even during the waiting period or when alert processing is disabled.

## Alerts with complex expressions

Currently the alerts condition is limited to the simple condition described earlier. If you need to use a more complex expression, you can combine the alert with a math expression like this:

```text
Math; HeatersOverheatedCondition; Heater1 > 500 || Heater2 > 500 || Heater3 > 500 || Heater4 > 500 || Heater5 > 500
Alert; HeatersOverheated; HeatersOverheatedCondition > 0; oven off
```