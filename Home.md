# Features

## Debouncing

First principle: Slack is *always* updated when a new alert is received (with exceptions for snoozing).  To prevent spam, contiguous alerts of the same type are rolled into the same message. For example:

```
bot: prod is down!
bot: prod is down!
```

Becomes

```
klaxer: [x2] prod is down!
```

This is accomplished by querying the most recent chat message in the alert channel's history, and, if it is similar, updating it instead of posting a new one.

# Sources

Alert sources pipe to Klaxer instead of Slack. A prioritized list of sources:

1. Sensu
2. GitLab (build, MR, comments, etc.)
3. JIRA
4. Other?

## Checks

Incoming alerts are handled as follows

1. Transformed to common message type (e.g. `class Alert`)
2. Classified based on rules (e.g. `alert.state = 'critical' if 'keepalive' in alert.text else 'warning'`)
3. Filtered based on rules (e.g. junk an alert if a string is in the body or if it came from a CI bot).
4. Filtered based on user interactions (e.g. bail if we've snoozed the notification type snoozed).
5. Enriched based on custom rules (e.g. all alerts with 'keepalive' have '@deborah' appended to them so Deborah gets an extra level of notification priority.
6. The target channel gets queried for the most recent message. If it's identical, perform rollup. Otherwise, post the alert.

# Actionable notifications

Probably best handled after we get everything else knocked out, it'd be nice to have menus and buttons on bot messages to:

* Snooze a notification by type or class (e.g. snooze all keepalive notifications for this instance, snooze all disk usage alerts).
* Assigning alerts to users