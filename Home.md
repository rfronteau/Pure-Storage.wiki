# check_purestorage.pl

This page describe how to use my plugin to check API Array Pure Storage result.

## Prerequisite

First, Generate an user Token ID on Web interface of Array PureStorage. You need this to talk with API.

## COMMANDS

Without Threshold : iostat, bandwidth, array-latency, hardware, drive, alert
    $USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m $_SERVICEMODE$

With Threshold : array-size
    $USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m $_SERVICEMODE$ -w $_SERVICEWARNING$ -c $_SERVICECRITICAL$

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

    $USER1$/check_purestorage.pl -H $HOSTADDRESS$ -t $_HOSTTOKEN_ID$ -m hardware

### EVENTLOG

This mode catch Flagged "true" Event alert Message from Array Pure Storage.
