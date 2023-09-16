# Config

The example config has enough pre-configuration for you to be able to get the gist of what is going on, but if you need extra help, here is a list of all configurable options. This list may not always be up to date but the example configuration will be. 

All options must be configured at this stage, so if you are unsure what values to input or change, leave them as default (you must change irc.server & irc.channels at a minimum).

IRC

| Variable   | Description | Options/Example |
| --------   | -------- | ---------- |
| server     | The IRC server to connect to     | URL or IP |
| port     | The port which you want to connect to the server on     | Port Number |
| ssl     | Toggle SSL for the connection to the server     | true/false |
| channels     | Array list of channels the bot will join | ["#example1", "#example2"] |
| nickname     | Nickname     | mercury |
| username     | Username     | mercury | 
| realname     | Real Name     | git.supernets.org/hgw/mercury |
| autorejoin     | Auto Rejoin if bot is disconnected (this does not include crashes, Docker will handle auto-restarts in that case)    | true/false |
| prefix | Client command prefix | Anything I suppose, default is m! |

Flood Protection

| Variable   | Description | Options/Example |
| --------   | -------- | ---------- |
| flood_protection     | Queue messages to prevent excess flood kicks     | true/false |
| flood_protection_delay     | How long to queue messages for if floodprotection is enabled     | Number (milliseconds) |
| command_listen_timeout | Timeout for the command listener, prevents the client from responding to spammed commands and getting banned, I recommend leaving this at the default value. Enabled irrespective of flood_protection unless set to 0 | Number (milliseconds) |

Error Handling

| Variable   | Description | Options/Example |
| --------   | -------- | ---------- |
| error_logging | Toggling sending console errors to IRC | true/false |
| error_channel | Channel to send console errors to | #channel |
| error_channel_pass | Password for the nominated error_channel, if it exists, leave this variable blank if not | Channel Password |

Colours

[See here for a guide on colour codes](https://modern.ircdocs.horse/formatting.html#color)

| Variable   | Description | Options/Example |
| --------   | -------- | ---------- |
| date | Feed date colour | 00-98 |
| brackets | Brackets colour | 00-98 |
| title | Feed title colour | 00-98 |
| author | Feed author colour | 00-98 |
| body | Feed main text content colour | 00-98 |
| link | Feed link colour | 00-98 |
| help_logo | Colour of logo in m!help, if enabled | 00-98 |
| help_motd | Colour of MOTD in m!help, if enabled | 00-98 |
| warning | Colour of "WARNING" in warning messages | 00-98 |
| error | Colour of "ERROR" in error messages | 00-98 |

Feed

| Variable | Description | Options/Example |
| -------- | ----------- | --------------- |
| useragent | User agent to use for requests, required to prevent error 403's from some sites. I recommend leaving the default as-is, the Firefox user agent is known good for all uses | Mozilla/5.0 (Macintosh; Intel Mac OS X 13.4; rv:109.0) Gecko/20100101 Firefox/114.0 |
| body_max_chars | How many main body characters to allow in any one post, to prevent single posts being split in to multiple messages | Number (characters) |
| time_format | Time format to use for post timestamps | DD MMM YYYY HH:mm:ss ZZ |
| timezone | IANA time zone to use for post timestamps | GMT (for GMT) or Pacific/Auckland (for other) |
| default_amount | Default amount of feed entries to post if the amount specified can not be achieved | 5 is recommended |

Twitter 

| Variable | Description | Options/Example |
| -------- | ----------- | --------------- |
| nitter_instances | Array list of Nitter instances for the bot to cycle through (prevents load on any one instance). Domain name only, the rest is preformatted. | ["nitter.id4.us", "nitter.pufe.org"] |
| default_amount | Default amount of tweets to post if the amount specified can not be achieved | 5 is recommended |

Misc

| Variable | Description | Options/Example |
| -------- | ----------- | --------------- |
| display_help_logo | Display the Mercury logo in m!help | true/false
| logging | Toggle logging actions to the terminal output, good for debugging | true/false

MOTD

| Variable | Description | Options/Example |
| -------- | ----------- | --------------- |
| enable | Toggle the MOTD in m!help. Setting version sets the output to the value of version below | true/false/version |
| list | Array list of all MOTD outputs, randomised when m!help is run | ["Output 1", "Output 2"] |
| version | Version of Mercury, this setting will be replaced soon. | Version |