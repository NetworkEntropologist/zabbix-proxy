# zabbix-proxy

A minimal Zabbix Proxy appliance image for VM deployment, with a simple provisioning interface.

⚠️ **Status: Work in Progress** ⚠️

This project is under active development and should currently be considered
experimental. Interfaces, behavior, and internal structure are likely to change.

## Current state

Early stages. A working Docker Compose configuration for the Zabbix Proxy exists, and the VM image concept is being explored.

## What this project does (and will do)

- Packages the Zabbix Proxy as a minimal Debian-based VM appliance image
- Provides a simple provisioning interface for first-boot configuration

## Assumptions and prerequisites

- An existing Zabbix Server 7.0.x instance
- Network access from the appliance to the Zabbix Server on TCP/10051
- The proxy must be registered in the Zabbix Server UI (**Administration → Proxies**) with a name matching the configured hostname

## Contributions and Contact

Although this is a public repository, this project is not currently open for contributions.
However, this status will more than likely change in future.

For any questions, queries or anything else, please do not hesitate to contact me via GitHub.

## Licensing

This project is licensed under the MIT License.
See the `LICENSE` file for details.
