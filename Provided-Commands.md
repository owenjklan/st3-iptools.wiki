The IPTools plugin provides several commands, available as a context menu via right click. All commands work on the text that is selected in the current view.

## GeoIP Lookup
The default configuration will make a request to [ipinfo.io](https://ipinfo.io) for GeoIP information of a selected IPv4 address. The following information will be presented in a pop-up, with each item having a "Copy" link, allowing content to be copied to the clipboard:
* Organisation - This will frequently specify the Autonomous System (AS) Number
* City
* Region - For instance, state, principality or province
* Country
* Time Zone
* Location - in latitude and longitude

## IPv4 DNS Lookup
The default configuration relies upon the Dig command (currently only tested on Linux) to resolve a host name to all available IPv4 addresses. Each address is accompanied by a "Copy" link, allowing content to be copied to the clipboard.

Details of configuring this command can be found [here](https://github.com/owenjklan/st3-iptools/wiki/Plugin-Settings#ip_lookup_cmd).

## DNS TXT Record Lookup
The default configuration relies upon the Dig command (currently only tested on Linux) to query all available DNS TXT records for a given host name or IPv4 address. Each result is accompanied by a "Copy" link, allowing content to be copied to the clipboard.

Details of configuring this command can be found [here](https://github.com/owenjklan/st3-iptools/wiki/Plugin-Settings#txt_lookup_cmd).

## WHOIS Lookup
Performs a WHOIS information lookup of the supplied host name. The default configuration makes a request against [whois.com](https://whois.com). The raw data of the WHOIS response is opened in a new tab.

Details of configuring this command can be found [here](https://github.com/owenjklan/st3-iptools/wiki/Plugin-Settings#whois_lookup_cmd).