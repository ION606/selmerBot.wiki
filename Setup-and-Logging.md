### Commands
* _setup help [welcome, logs]_ - Get help using various setup commands
* _setup welcome_channel \<channel name>_ - Set a welcome channel
* _setup welcome_message \<message>_ - Set a welcome message
* _setup keep_logs \<true, false>_ - Toggle moderation logging in your server
* _setup log_channel \<channel name>_ - Set the logging channel
* _setup log_severity \<none, low, medium, high>_ - set the log severity threshold (See the Notes section for more info)

***

### Command Severity Levels

* none - _unmute, unban_
* low - _mute_
* medium - _kick_
* high - _ban_

***

### Notes
* When setting the log severity, setting the tier will also include **all higher tiers**
    * For example, using _!setup log\_severity none_ will log things from every severity



***
