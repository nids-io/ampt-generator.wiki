## Requirements

ampt-generator currently requires Python 3 and has been tested on Python
3.5.2. Support for Python 2.7 is planned for the future.

### Scapy support

A key dependency of ampt-generator currently is the Scapy packet crafting
library. The package relies on the [scapy3k][scapy3k] fork with Python 3
support and other improvements. Scapy has library dependencies that should be
available before proceeding with ampt-generator installation. It is
recommended to install the Scapy package from your target OS to correctly
install dependencies. The Scapy Python module will then be installed during
ampt-generator installation.

### Environment

It is recommended to install ampt-generator into a Python virtual environment
(virtualenv). In Python 3.5, the following example works (place the virtual
environment where desired, in this example we use `~/venv.d/ampt-generator`):

    mkdir -p ~/venv.d
    pyvenv ~/venv.d/ampt-generator
    source ~/venv.d/ampt-generator/bin/activate

The remainder of setup is completed within the virtual environment. To exit
the virtualenv, use the `deactivate` command.

The preferred installation method is to use Pip. ampt-generator uses
[Flask][flask], and a few other libraries; all of these will be installed
automatically.

## Setup

Install ampt-generator from PyPI:

    pip install ampt-generator

Or, install from a Git checkout:

    git clone https://github.com/nids-io/ampt-generator.git
    cd ampt-generator
    pip install .

This installs ampt-generator into the virtualenv. 

## Running AMPT Probe Generator

### Starting server

ampt-generator is designed to enable one-command startup, with no requirement to
deploy the instance behind a standard web server like Apache or Nginx.

    $ sudo ampt-server
     * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)

By default the server binds to the loopback address, which is useful for
testing.

### IDS rule output

Use the `ampt-rulegen` command to output an rule that can be used on NIDS sensors (Suricata, Snort) to alert on healthcheck packets for monitored segments.

    $ ampt-rulegen
    alert ip any any -> any any (msg:"NIDS HEALTH MONITORING"; content:"|30633536663939622d636636362d343637392d396265322d3362363338346332373538362e4e4944535f4845414c54485f434845434b|"; fast_pattern:only; reference:url,github.com/nids-io/ampt-generator; sid:3900001; rev:1;)

Add this IDS rule to any Snort or Suricata sensors that are inspecting traffic
for AMPT Monitored Segments.


[suricata]: https://suricata-ids.org/  "Suricata free and open source, mature, fast and robust network threat detection engine"
[snort]: https://www.snort.org/  "Snort open source intrusion prevention system"
[flask]: http://flask.pocoo.org/  "Flask is a microframework for Python based on Werkzeug, Jinja 2 and good intentions"
[peewee]: http://docs.peewee-orm.com/en/latest/  "Peewee is a simple and small ORM"
[cryptography]: https://cryptography.io/en/latest/  "Python library which exposes cryptographic recipes and primitives"
[scapy3k]: https://github.com/phaethon/scapy  "Network packet and pcap file crafting/sniffing/manipulation/visualization security tool (based on scapy) with python3 compatibility"
[ampt_manager]: https://github.com/nids-io/ampt-manager  "Management service for the AMPT passive network tools monitor"
[ampt_generator]: https://github.com/nids-io/ampt-generator  "Healthcheck packet generator for the AMPT passive network tools monitor"
[ampt_monitor]: https://github.com/nids-io/ampt-monitor  "Sensor alert monitor core package for the AMPT passive network tools monitor"

