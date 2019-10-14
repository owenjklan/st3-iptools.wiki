# Plugin Settings
This page details the settings that can be configured.

### ip_lookup_cmd
This setting allows configuration of the program used to make DNS host name-to-IPv4 address lookups. The hostname to lookup will be passed into this command as `${hostname}`.

Example configuration:
`/usr/bin/dig -t a ${hostname} +short`

### txt_lookup_cmd
This setting allows configuration of the program used to make DNS TXT record lookups for a given hostname/IPv4 address. The hostname to lookup will be passed into this command as `${hostname}`.

Example configuration:
`/usr/bin/dig -t txt ${hostname} +short`

### whois_lookup_url
This setting allows configuration of the URL used to make WHOIS queries. The hostname or IP address to perform a lookup on will be passed into this command as `${lookup_target}`.

Example configuration:
`https://whois.com/search.php?query=${lookup_target}`