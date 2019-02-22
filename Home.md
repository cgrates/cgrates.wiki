Welcome to **CGRateS**!

# Introduction

**CGRateS** is a versatile real-time enterprise billing engine. 

It can either work as _Online Charging System_ ([OCS](https://en.wikipedia.org/wiki/Online_charging_system)) or _Offline Charging System_. Given it's real-time requirements it is very fast in processing events, in usual cases reaching thousands of events processed simultaneously/per-second. 

Being a modular and non-intrusive software, it should be easily plug-able into existing infrastructure with a minimum of changes. 

On the other hand if one would like to run it in the cloud there should be no issues since each of the components is a micro-service and hence cloud-ready.

It is written in [Go](https://golang.org/) and the complete sources are published under [GPLv3](https://www.gnu.org/licenses/gpl-3.0.en.html), with no private/closed source add-ons. 

The software it is well supported by both community over community channels ([CGRateS Google group](https://groups.google.com/forum/#!forum/cgrates) and [IRC](http://webchat.freenode.net/?randomnick=1&channels=%23cgrates)) as well as commercially by [ITsysCOM GmbH](mailto:support@itsyscom.com)

# Features

The **CGRateS Development Team** is known to be features hungry and agile in developing new ones, hence the amount of functionality already built in the code.

Some of the existing features built in would be:

* Online/Offline Charging System (OCS)
* Multi-tenancy from day one
* Rating Engine with Derived Charging and A-Number rating
* Account Balances Management with Bundles
* Session or Event Charging with balance reservation and refunds
* CDR logging with support for Interim Records
* Fraud detection with automatic mitigation
* LCR with QoS/Bundles
* Call Statistics with pattern monitoring
* Diameter/Radius Server with process templates (standard agnostic)
* Built-in interfaces towards most popular open-source VoIP switches: [Asterisk](https://www.asterisk.org/), [FreeSWITCH](https://freeswitch.org), [Kamailio](https://www.kamailio.org) and [OpenSIPS](http://opensips.org/)
* Resource allocation controller
* Built-in High-Availability and Dynamic-Partitioning  support

