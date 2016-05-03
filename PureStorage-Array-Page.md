# check_purestorage.pl

This page describe how to use my plugin to check API Array Pure Storage result. It's the first version and It's not a perfect coding work ;-).

I don't test the drive mode and I don't remember if it's finish ;-P

## Prerequisite

First, Generate an user Token ID on Web interface of Array PureStorage. You need this to talk with API.

**Perl Dependency : **
* Data::Dumper
* REST::Client
* JSON
* Net::SSL
* Getopt::Std

## COMMANDS

Without Threshold : iostat, bandwidth, array-latency, hardware, drive, alert
`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m $_SERVICEMODE$`

With Threshold : array-size
`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m $_SERVICEMODE$ -w $_SERVICEWARNING$ -c $_SERVICECRITICAL$`

### HARDWARE
Ce mode permet de contrôler la bonne santé au niveau de : 
* Shelf Slot
* Controller
* Chassis
* Temperature
* Power Supply
* FAN
* Fiber Channel Port
* Ethernet Port
* IO Module
* SAS Port

`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m hardware`

### EVENTLOG

This mode catch Flagged "true" Event alert Message from Array Pure Storage.

`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m alert`

### IOSTAT

This mode is an metric check global IOPS of PureSotage Array. _(no threshold for the moment)_

`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m iostat`

### ARRAY-LATENCY

This mode is an metric check global latency of PureSotage Array. _(no threshold for the moment)_

`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m array-latency`

### BANDWIDTH

This mode check bandwidth of PureSotage Array. _(no threshold for the moment)_

`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m bandwidth`

### ARRAY-SIZE

This mode check percent used size of PureSotage Array.

`$USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m array-size -w 85 -c 90`