[[images/ampt_logo_300.png]]

----

**Note**: AMPT is currently in [alpha][alpha] status and development is underway.

----

See **[AMPT][ampt_wiki_about]** for more information on the AMPT framework and
the problems it solves.

## ampt-generator

The AMPT Probe Generator is an IP packet crafting service supporting health
check packet generation for the AMPT passive network tools monitor. It is
simple to deploy and provides the following:

* Simple web API for ingestion of packet probe requests and service health pings
* One off simple packet generation support
* Output of IDS rule for currently configured healthcheck packet format

Other AMPT components include:

* [ampt-manager][ampt_manager] -  Management service for the AMPT passive
  network tools monitor
* [ampt-monitor][ampt_monitor] -  Sensor alert monitor core package for the
  AMPT passive network tools monitor

Continue to [[Installation]] for information on setup.


[ampt_generator]: https://github.com/nids-io/ampt-generator
[ampt_manager]: https://github.com/nids-io/ampt-manager
[ampt_monitor]: https://github.com/nids-io/ampt-monitor
[ampt_wiki_about]: https://github.com/nids-io/ampt-manager/wiki/AMPT
[alpha]: http://www.mememaker.net/static/images/memes/4455837.jpg  "This is alpha!"

