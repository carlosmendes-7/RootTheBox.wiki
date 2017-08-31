By default Root the Box looks for a configuration file in ```./files/rootthebox.cfg``` if none exists, a default configuration is used. To write the default configuration to disk run the command ```rootthebox.py --save```. This command can also be used to save any additional command line options to the config file. For example ```rootthebox.py --save --logging=debug``` will write the logging setting into the config file. Command line arguments always take precedence over settings stored in the configuration file.


# [Server]
### port
> Integer [1 - 65535]

The Web server is bound to this listen port, default is 8888 but you'll most likely want to change this for production deployments. Keep in mind that websockets will need to connect-back to this port too, so take care if  you're planning to deploy Root the Box behind a reverse proxy.

### origin
> String 

Set __origin__ to your local IP/hostname with a `ws://` prefix, for example if your server's address is 192.168.1.1 and you're running the application on port 80, this setting should be ```ws://192.168.1.1```. This value is that websocket connections will be validated against so it's important to get it right!

### theme
> String

Default theme .css file, these are located in __static/css/themes/__.

### ssl
> Boolean

Enable/disable SSL server, you'll need to manually setup an HTTP/302 to HTTPS if you want it.
**NOTE:** Enabling this feature also enables the Strict-Transport-Security HTTP header! 

### certfile
> String

Certificate file path (e.g. __./foo.crt__)

### keyfile
> String

Key file path (e.g. __./bar.key__)

### x_headers
> Boolean

When __x-headers__ is set to __True__, the application will honor the real IP address provided by a load balancer in the _X-Real-Ip_ or _X-Forwarded-For_ HTTP header.

__NOTE:__ This can affect the admin IP address security restrictions; if you enable this setting it is important that clients cannot directly send requests to the application, or they can manually add an arbitrary _X-Forwarded-For_ header. 

### admin_ips
> List of Strings ['IP Address', 'IPAddress2']

Comma separated list of IPs that can access the administrative web interface, for example: ```admin_ips = ['127.0.0.1', '192.168.0.25', '10.34.0.2']```. By default only `127.0.0.1` is allowed to access the admin interface.

# [Cache]
### memcached_host
> String

The memcached host

### memcached_port
> Integer [1 - 65535]

The memcached listen port

### session_age
> Integer [seconds]

The number of seconds each session can be alive without activity.


# [Recaptcha]

### use_recaptcha
> Boolean

Enable/disable the use of ReCAPTCHA for updating user bank account passwords.

### recaptcha_api_key
> String

Recaptcha private key; get one at [http://recaptcha.com](http://recaptcha.com).

# [Database]
### sql_dialect
> String [mysql | postgresql | sqlite]

The determines the database type, Root the Box supports __mysql__, __postgresql__, or __sqlite__; defaults to __mysql__ if an invalid dialect is used.

### sql_database
> String

This is the name of the database the application should connect to. If SQLite is used, this will be the filename of the database.

### sql_host
> String

The database hostname.

### sql_user
> String

The database user, leave blank or set to __RUNTIME__ if you want to prompt for credentials when the application starts, this keeps sensitive db credentials out of plain-text config files, and is recommended for production. This setting is not used for SQLite databases.

### sql_password
> String

The database user's password, leave blank or set to __RUNTIME__ if you want to prompt for credentials when the application starts, this keeps sensitive db credentials out of plain-text config files, and is recommended for production. This setting is not used for SQLite databases.


### log_sql
> Boolean

Set this to __True__ to log SQL queries made by the ORM, these queries may contain sensitive information!  Enable only when you need to debug problems. _Very verbose_ when enabled.

# [Game]
### game_name
> String

The game name which appears in Web UI. This can also be configured in the administrative interface.


### public_teams
> Boolean

Allow users to create their own teams, if this is disabled an administrator must create teams for users to join. This can also be configured in the administrative interface.


### max_team_size
> Integer [0 < ]

The maximum number of players which can join any one team. This can also be configured in the administrative interface.

### restrict_registration
> Boolean

Require a registration tokens when creating an account, registration tokens are created in the administrative interface, and must be distributed manually to players. Enable this if you need to control the number of accounts players can create. This can also be configured in the administrative interface.

### use_black_market
> Boolean

Enable/disable use of the black market unlock features, this includes the Federal Reserve, SWAT, and the Source Code Market. This can also be configured in the administrative interface.

### use_bots
> Boolean

Enable/disable botnet the features. This can also be configured in the administrative interface.

### whitelist_box_ips
> Boolean

Whitelist the IPs bots can connect from, enable this if you know all of the IPs of your boxes ahead of time and want additional restrictions on where bots can connect from.

### bot_reward
> Integer [0 < ]

Reward amount for each bot per interval.

### bot_reward_interval
> Integer [minutes]

Award botnets every so many minutes.

### history_snapshot_interval
> Integer [minutes]

Take game snapshots for history graphs every so many minutes, this data is used to generate the history graphs on the scoreboard.

### max_password_length = 7
> Integer [0 < ]

The number of chars a user can have for their "bank password".

###password_upgrade_cost
> Integer [0 < ]

Upgrade base costs.

### bribe_cost

This is for SWAT requests