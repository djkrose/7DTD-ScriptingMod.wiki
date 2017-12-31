All events can be logged to console and server logfile with full event data in JSON format. Server managers usually connect to the 7DTD server via telnet and listen to the console. They can then catch those events, parse the data, and react accordingly with whatever you have defined.

### Command `dj-log-events`

Logging events is incredibly performant (~0.01 ms per event) but must still be enabled by you for each event, because on a busy server some events are called frequently (many times a second) and can fill up your logfile fast.

See: `help dj-log-events`

```text
Allows managing event logging to the server console. By default no events are logged, but logging can be enabled
or disbaled for each or all supported events individually. Log entries will contain additional event data in JSON
format.

Currently supported events: [...]

Usage:
    1. dj-log-events
    2. dj-log-events <event(s)> </on|/off>
    3. dj-log-events all </on|/off>

1. Lists all currently logged events.
2. Enables or disables logging for the given events. Example: dj-log-events playerDied playerLevelUp /on
3. Enables or disables logging for ALL events. Example: dj-log-events all /off
```

Therefore, with the command `dj-log-events all /on` you can enable logging for all events and see what they do. However, on a busy live server you should **only enable logging for events you are interested in**, otherwise your logfile can grow large really fast. The help text lists all available event names (omitted above).

### Output Example

Here are some example event log entries:

<pre>
2017-12-12T17:15:27 80.718 INF [SCRIPTING MOD] [EVENT] [<b>gameStatsChanged</b>] {"gameState":"EnemyCount","oldValue":0,"newValue":1}
2017-12-12T18:20:52 47.011 INF [SCRIPTING MOD] [EVENT] [<b>entityLoaded</b>] {"entityType":"EntityMinibike","entityId":2787991,"entityName":"minibike","position":{"x":-2462,"y":113,"z":780}}
2017-12-12T18:20:57 24.023 INF [SCRIPTING MOD] [EVENT] [<b>playerExpGained</b>] {"expGained":2509,"expToNextLevel":1440,"levelUp":false,"clientInfo":"playerName":"djkrose","steamId":"76561198028632449","ownerSteamId":"76561198028632449","entityId":2912955,"ip":"127.0.0.1","ping":0}}
</pre>

Each event contains the tag `[EVENT]`, followed by the event name in brackets, followed by event data in a single-line JSON string. See [Event List](Event-List) for possible JSON values.

This can be easily parsed by third-party managers to perform custom operation, either on the server or outside (like posting data to a website or updating a database).

Here is a C# example of how you could parse an event log line:
```cs
var log = "2017-12-16T03:40:58 18.898 INF [SCRIPTING MOD] [EVENT] [gameStatsChanged] {someData:1;someOtherData:2}";
var match = Regex.Match(log, @"^(.+?) (.+?) INF \[SCRIPTING MOD\] \[EVENT\] \[(.+?)\] ({.*})");
if (match.Success)
{
    string eventType = match.Groups[3].Value;
    string eventJson = match.Groups[4].Value;
    
    // Do stuff with the event
}
```
