Replacement for the ToDo file in the source!

Old ToDo from the source:
* Fix output so that when run from init.d important stuff gets logged
* Allow the use of rulesets in the forwarding chains
* Debconf for picking interfaces -> classes
* Command line option to use iptables-test debugging 
* Some smarter rulesets (ECN? NFS?)
* ~~ULOG~~ NFLOG support, not LOG

Jamie's wishlist:
* Add a /etc/bearwall/bearwall.conf file to start allowing configuration outside of the ruleset
 * For a start, configure the LOG rules for the default rulesets - LOG, NFLOG, no log etc
 * Other shit that I forget right now

Chris's wishlist:
* Have stricter versions of udp-strict and tcp-strict
  * What do you want that's stricter about them?
* ~~Produce bearwall output (rule errors, etc) when init script is used~~
* Have proper syslog support for bearwall output
* ~~Don't take 40+ seconds to generate and apply a firewall to a machine with many rules/interfaces blocking forwarding the whole time~~

Nathan's wishlist:
* Add more useful and common rulesets (ssh ratelimiting)
  * Yup, there should be piles of better rulesets.
* Custom rulesets can be specified in /etc and not just /usr
  * Yeah a search path would be nice.
* Warning when you don't have a config for the loopback
  * Just create one by default in the directory.
* Warning when a file exists in interfaces.d without a .if extension (possibly provide a script to assign a class to an existing interface?)
  * Once upon a time it didn't require any extension and there was a myriad of ways to screw yourself (eg with eth0~ backup files).  Warning about this is probably worthwhile, but annoying in Bash.
* Provide a nice way to manipulate the OUTPUT(nat) chain (so I can rewrite outbound ports)