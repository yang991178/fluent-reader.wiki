## Services

Starting from Version 0.7.0, you can use Fluent Reader with RSS services to enable syncing with other devices. 

If you have local sources prior to connecting to a service that share the same source URLs, local articles will 
be removed while custom rules and preferences will be kept. You can opt to import groups from services, but they 
will not stay synced with the service once imported. 

Currently, the following services are supported. To suggest a new service, see [this issue](https://github.com/yang991178/fluent-reader/issues/23).

### Fever API

Supported since Version 0.7.0.

Tested with [Tiny Tiny RSS Fever plugin](https://github.com/HenryQW/tinytinyrss-fever-plugin). 
Miniflux won't work as of release 2.0.22 due to [an issue in their Fever API implementation](https://github.com/miniflux/miniflux/issues/750).

## Rules

### Getting started

You can set up series of rules that are specific to each subscription source. Rules are executed in order and can be cascaded. 
To test the effects of rules, input the title and content of an article into the bottom of the page after creating a rule. 

Simply entering the desired keywords works for most use cases, 
but it is recommended for users to [learn more about regular expressions](https://en.wikipedia.org/wiki/Regular_expression). 
Entering `.` in the regular expression field would result in a rule that matches all articles.

### Sending push notifications

Starting from version 0.6.0, rules can be used in conjunction with the "fetch automatically" option under "preferences". 
When an article that matches a rule with the action "notify if fetched in background" arrives, a notification with the title 
of the article would be sent. 

To turn off sound for notifications, go to the system settings. 

## Keyboard shortcuts

### Global

| Key | Function |
| :---: | --- |
|`Tab` | Switch focus between articles and menu |
| `F1` | Toggle menu |
| `F2` | Toggle search |
| `F5` | Refresh |
| `F6` | Mark all as read |
| `F7` | Toggle notifications |
| `F8` | Toggle views menu | 
| `F9` | Open settings |

### Focused on an article in list

| Key | Function |
| :---: | --- |
| `↑` `↓` `←` `→` | Navigate focus between articles |
| `Enter` / `Space` | Open article using default option | 
| `B` | Open externally |
| `M` | Mark as read / unread |
| `S` | Star / remove star |
| `H` | Hide / unhide |

### Focused in article view

| Key | Function |
| :---: | --- |
| `Esc` | Dismiss article |
| `←` `→` | Previous / next article |
| `L` | Load webpage | 
| `B` | Open externally |
| `M` | Mark as read / unread |
| `S` | Star / remove star |
| `H` | Hide / unhide |