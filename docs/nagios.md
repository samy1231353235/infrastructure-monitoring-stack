# Nagios lab findings

| Measurement | Worksheet value |
|---|---:|
| Processor memory used | 196,117,744 bytes |
| Processor memory free | 644,804,288 bytes |
| Processor memory total | 840,922,032 bytes |
| 75% used threshold | 630,691,524 bytes |
| 90% used threshold | 756,829,829 bytes |

The worksheet has inconsistent memory warning wording (80% in the introduction, 75% in the calculation); the submitted calculation uses 75%. CPU average was queried using the Cisco MIB index 7. Do not assume an OID index is universal across router models.

NRPE and WMI scope: DNS status/process memory; uptime, DHCP status and free RAM. Config files and execution results remain to be retrieved. Do not disable a real firewall or use insecure legacy NRPE as a production solution.