# Heartbeats

A simple collection of callers, listeners, dashboards, and notifiers to monitor system health.

## Concept: 

- Caller notifies a listener, reporting the caller is in good health and indicating 
  a time when it will call again.
- Listener records the report
- Dashboard displays the most recent reports from all callers, indicating any
  that have not reported within the expected callback time.
- Notifiers monitor dashboards and send alerts of any overdue callers.

## Architecture:

- NOTE:  
  Callers, listners/dashboards, and notifiers are expected to be on separate servers
  though this is not required (e.g. for testing, same domain is fine; but in the
  expected scenario, any Hearbeats service may go offline for its own reasons,
  so we expect to have Heartbeats services running on separate servers, to monitor
  each other in case one goes offline.
- Caller: a script which accepts parameters for Listener and for payload elements
  (see payload); when invoked, calls specified Listener with:
  - payload:
    - a unique slug indicating its identity, e.g. "server 1"
    - callback time in seconds, e.g. "600"
    - dashboards (optional): comma-delimited string of dashboard names
    - extra data string (e.g. "http://server1.example.com, but don't tell.")
  - Headers:
    - X-auth: a secret token to validate its access to the listener
- Listener: receives reports from callers.
  - If X-auth header is not valid:
    - disregard and send 403.
  - Otherwise:
    - Determine dashboards from `dashboards` payload (or use default dashboard).
    - Determine relevant Dahboard Storage Directories for dashboards.
    - Touch a file named `slug` in each relevant Dashboard Storage Directory.
    - Write to that file a json array with these properties:
      - callback: callback interval in seconds
      - extra: extra data string
- Public Dashboard: displays real-time status on all files in the Dashboard
  Storage Directory. 
  - Determine the relevant Dashboard Storage Directory based on `dashboard` query
    parameter.
  - For each file in the Dashboard Storage Directory (i.e., each caller reporting
    to this Dashboard), listed alphabeitcally by slug, display these values in a
    tabular format:
    - Slug
    - Time of last report
    - Callback interval in seconds
    - Status: if current timestamp is later than (time of last report + callback
      interval in seconds), "REPORTED", else "OVERDUE".
  - Place somewhere on the page a message: "Callers overdue: N" where N is the
    number of overdue callers (if none overdue N=0).
- Private Dashboard: Same as Public Dashboard, but with an added column for Extra Data
  - Only visible after credentials validation.
- Notifier: a script which accepts a parameters identifying any number of Public
  Dashboards.
  - Polls the given set of Public Dashboards.
  - If any dashboards do not report "Callers overdue: 0", or are unavailable,
    sends a single notification pointing to those Public Dashboards.
    - Supported notification methods include: Pushover.
  - (Also consider using UptimeRobot or other mechanism for SMS notifications,
    to achieve redundant notification mechanisms.)

## Usage:

Expected to be used on multiple servers, as follows:

- Heartbeats Server 1:
  - Heartbeats:
    - Listener listens.
    - Public dashboard reports
    - Caller reports to listener on Heartbeats Server 2.
      - Every minute, via cron.
      - Slug "HeartbeatServer1"
      - Callback interval in seconds: 61
- Heartbeats Server 2:
  - Heartbeats:
    - Listener listens.
    - Public dashboard reports.
    - Caller reports to listener on Heartbeats Server 1.
      - Every minute, via cron.
      - Slug "HeartbeatServer2"
      - Callback interval in seconds: 61
- Web server A:
  - Monit or other mechanism aims to correct any issues with critical services
    within 5 minutes.
  - Every minute, via cron, custom script (not part of this project) tests for
    valid system status (e.g. apache, mysql, and php-fpm are all running); if
    system status is valid, script invokes caller for both Heartbeats Server 1
    AND Heartbeats Server 2, with payload arguments:
    - Slug "Web Server A"
    - Callback interval in seconds: 360 (i.e., we expect to call back every 60
      seconds, but don't worry if we miss a couple of cycles, up to 6 minutes).
- Other web servers: same as Web Server A.
- Heartbeats Server 3:
  - Every minute, via cron, invoke Heartbeats Notifier for Heartbeats Dashboards
    on Heartbeats Server 1 and Heartbeats Server 2.
  - Caller reports to listener on Heartbeats Server 1 AND Heartbeats Server 2:
    - Slug "Heartbeats Server 3"
    - Callback interval in seconds: 61

## Usage Rationale

- In the above usage, we have two Heartbeats services with listers/dashboards,
  which report to each other.
- These services are also listening for calls from:
  - Heartbeats Server 3 (which runs the Notifier).
  - All webservers.
- Dashboards of both listening Heartbeats services will display outages for
  - Heartbeats Server 3 (which runs the Notifier).
  - All webservers.
- The Notifier on Heartbeats Server 3 will send Pushover notifications if any 
  dashoard is offline or if any callers are overdue.
- For redundant alerts (e.g. in case Pushover or Heartbeats Server 3 are offline), 
  configure an UptimeRobot monitor on one of the dasbhoards (e.g. Heartbeats Server 1)
  and test for keyword "Callers overdue: 0", with SMS notification. This will
  generate an sms alert if the given Dashboard itself is offline, OR if it reports
  any callers overdue (i.e., any web server or any of the other Heartbeats servers).

## Proposed config file:
```php
<?php

$config = [
  // 'caller' must be configured on any server running callers.
  'caller' => [
    // 'listeners': the set of available listeners by name, with requiste properties
    // for calling that listener.
    'listeners' => [
      'example-caller-name' => [
        'url' => 'https://example.com/heartbeats/listener',
        'token' => 'example-token-string',
      ],
    ],
  ],

  // 'listener' must be configured on any server running a listener. Expect one listener per server.
  'listener' => [
    'token' => 'example-token-string',
    // Storage directory must be web-writable. Listener will attempt to make this
    // directory inaccessble for direct access via .htaccess rules, but you are
    // encouraged to place this directory outside of the web document root.
    'storage-directory' => '[docroot]/../heartbeats-storage'
  ],
  
  // 'notifier' must be configured on any server running a notifier. Expect one notifier per server.
  'notifier' => [
    // 'pushover' must be configured for any notifier using Pushover.
    'pushover' => [
      "token" => "EXAMPLE_APP_TOKEN",
      "user" => "EXAMPLE_USER_KEY",      
    ],
  ],
];
```
