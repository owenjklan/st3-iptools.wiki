# Plugin Settings
This page details the settings that can be configured.

### python_3_path
This setting allows the plugin to import python modules outside of the basic Sublime Text 3 environment. For example, the Python Requests library is an excellent library for making and handling HTTP requests. Requests is used for several functions: WHOIS lookup, GeoIP lookup etc.

Example configuration:
`/usr/lib/python3/dist-packages`

### ip_lookup_cmd
This setting allows configuration of the program used to make DNS host name-to-IP address lookups. The hostname to lookup will be passed into this command as `${hostname}`.

Example configuration:
`/usr/bin/dig -t a ${hostname} +short`

### whois_lookup_url
This setting allows configuration of the URL used to make WHOIS queries. The hostname or IP address to perform a lookup on will be passed into this command as `${lookup_target}`.

Example configuration:
`https://whois.com/search.php?query=${lookup_target}`