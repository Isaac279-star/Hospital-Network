# Cabling

Every physical link in the Packet Tracer file.

## Network devices

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| BACKUP ISP | Serial0/0/1 | BRANCH-R | Serial0/1/1 | Serial |
| BRANCH-GWA | FastEthernet0/24 | BRANCH-Multilayer S1 | FastEthernet0/6 | Crossover |
| BRANCH-Multilayer S1 | GigabitEthernet0/1 | BRANCH-R | GigabitEthernet0/0 | Crossover |
| BRANCH-Multilayer-S2 | FastEthernet0/1 | NSO | FastEthernet0/23 | Crossover |
| BRANCH-Multilayer-S2 | FastEthernet0/3 | HR | FastEthernet0/23 | Crossover |
| BRANCH-Multilayer-S2 | FastEthernet0/4 | MK | FastEthernet0/23 | Crossover |
| BRANCH-Multilayer-S2 | FastEthernet0/5 | FIN | FastEthernet0/23 | Crossover |
| BRANCH-Multilayer-S2 | FastEthernet0/6 | BRANCH-GWA | FastEthernet0/23 | Crossover |
| BRANCH-Multilayer-S2 | GigabitEthernet0/1 | BRANCH-R | GigabitEthernet0/1 | Crossover |
| BRANCH-R | Serial0/0/0 | HQ-R | Serial0/0/1 | Serial |
| BRANCH-R | Serial0/0/1 | MAIN ISP | Serial0/0/0 | Serial |
| CS | FastEthernet0/23 | HQ-Multilayer-S2 | FastEthernet0/5 | Crossover |
| CS | FastEthernet0/24 | HQ-Multilayer-S1 | FastEthernet0/5 | Crossover |
| FIN | FastEthernet0/24 | BRANCH-Multilayer S1 | FastEthernet0/5 | Crossover |
| GWA | FastEthernet0/23 | HQ-Multilayer-S2 | FastEthernet0/6 | Crossover |
| GWA | FastEthernet0/24 | HQ-Multilayer-S1 | FastEthernet0/6 | Crossover |
| HL | FastEthernet0/23 | BRANCH-Multilayer-S2 | FastEthernet0/2 | Crossover |
| HL | FastEthernet0/24 | BRANCH-Multilayer S1 | FastEthernet0/2 | Crossover |
| HQ-Multilayer-S1 | GigabitEthernet0/1 | HQ-R | GigabitEthernet0/0 | Crossover |
| HQ-Multilayer-S2 | GigabitEthernet0/1 | HQ-R | GigabitEthernet0/1 | Crossover |
| HQ-R | GigabitEthernet0/2 | SSS-S | GigabitEthernet0/1 | Crossover |
| HQ-R | Serial0/0/0 | MAIN ISP | Serial0/0/1 | Serial |
| HQ-R | Serial0/1/1 | BACKUP ISP | Serial0/0/0 | Serial |
| HR | FastEthernet0/24 | BRANCH-Multilayer S1 | FastEthernet0/3 | Crossover |
| IT | FastEthernet0/23 | HQ-Multilayer-S2 | FastEthernet0/4 | Crossover |
| IT | FastEthernet0/24 | HQ-Multilayer-S1 | FastEthernet0/4 | Crossover |
| MER | FastEthernet0/23 | HQ-Multilayer-S2 | FastEthernet0/2 | Crossover |
| MER | FastEthernet0/24 | HQ-Multilayer-S1 | FastEthernet0/2 | Crossover |
| MK | FastEthernet0/24 | BRANCH-Multilayer S1 | FastEthernet0/4 | Crossover |
| MLOC | FastEthernet0/23 | HQ-Multilayer-S2 | FastEthernet0/1 | Crossover |
| MLOC | FastEthernet0/24 | HQ-Multilayer-S1 | FastEthernet0/1 | Crossover |
| MRM | FastEthernet0/23 | HQ-Multilayer-S2 | FastEthernet0/3 | Crossover |
| MRM | FastEthernet0/24 | HQ-Multilayer-S1 | FastEthernet0/3 | Crossover |
| NSO | FastEthernet0/24 | BRANCH-Multilayer S1 | FastEthernet0/1 | Crossover |

## Endpoints, servers and access points

| From | Port | To | Port | Cable |
|---|---|---|---|---|
| BRANCH-GWA | FastEthernet0/1 | PC11 | FastEthernet0 | Straight-through |
| BRANCH-GWA | FastEthernet0/2 | Printer11 | FastEthernet0 | Straight-through |
| BRANCH-GWA | FastEthernet0/3 | BRANCH-GWA-AP | Port 0 | Straight-through |
| CS | FastEthernet0/1 | PC4 | FastEthernet0 | Straight-through |
| CS | FastEthernet0/2 | CS-AP | Port 0 | Straight-through |
| CS | FastEthernet0/3 | Printer3 | FastEthernet0 | Straight-through |
| FIN | FastEthernet0/1 | PC10 | FastEthernet0 | Straight-through |
| FIN | FastEthernet0/2 | FIN-AP | Port 0 | Straight-through |
| FIN | FastEthernet0/3 | Printer10 | FastEthernet0 | Straight-through |
| GWA | FastEthernet0/1 | PC5 | FastEthernet0 | Straight-through |
| GWA | FastEthernet0/2 | GWA-AP | Port 0 | Straight-through |
| GWA | FastEthernet0/3 | Printer4 | FastEthernet0 | Straight-through |
| HL | FastEthernet0/1 | PC6 | FastEthernet0 | Straight-through |
| HL | FastEthernet0/2 | HL-AP | Port 0 | Straight-through |
| HL | FastEthernet0/3 | Printer5 | FastEthernet0 | Straight-through |
| HR | FastEthernet0/1 | PC8 | FastEthernet0 | Straight-through |
| HR | FastEthernet0/2 | HR-AP | Port 0 | Straight-through |
| HR | FastEthernet0/3 | Printer8 | FastEthernet0 | Straight-through |
| IT | FastEthernet0/1 | PC3 | FastEthernet0 | Straight-through |
| IT | FastEthernet0/2 | IT-AP | Port 0 | Straight-through |
| IT | FastEthernet0/3 | Printer13 | FastEthernet0 | Straight-through |
| MER | FastEthernet0/1 | PC1 | FastEthernet0 | Straight-through |
| MER | FastEthernet0/2 | MER-AP | Port 0 | Straight-through |
| MER | FastEthernet0/3 | Printer1 | FastEthernet0 | Straight-through |
| MK | FastEthernet0/1 | PC9 | FastEthernet0 | Straight-through |
| MK | FastEthernet0/2 | MK-AP | Port 0 | Straight-through |
| MK | FastEthernet0/3 | Printer9 | FastEthernet0 | Straight-through |
| MLOC | FastEthernet0/1 | PC0 | FastEthernet0 | Straight-through |
| MLOC | FastEthernet0/2 | MLOC-AP | Port 0 | Straight-through |
| MLOC | FastEthernet0/3 | Printer0 | FastEthernet0 | Straight-through |
| MRM | FastEthernet0/1 | PC2 | FastEthernet0 | Straight-through |
| MRM | FastEthernet0/2 | MRM-AP | Port 0 | Straight-through |
| MRM | FastEthernet0/3 | Printer2 | FastEthernet0 | Straight-through |
| NSO | FastEthernet0/1 | PC12 | FastEthernet0 | Straight-through |
| NSO | FastEthernet0/2 | NSO-AP | Port 0 | Straight-through |
| NSO | FastEthernet0/3 | Printer12 | FastEthernet0 | Straight-through |
| SSS-S | FastEthernet0/1 | DNS-SERVER | FastEthernet0 | Straight-through |
| SSS-S | FastEthernet0/2 | EMAIL-SERVER | FastEthernet0 | Straight-through |
| SSS-S | FastEthernet0/3 | DHCP-SERVER | FastEthernet0 | Straight-through |
| SSS-S | FastEthernet0/4 | WEB-SERVER | FastEthernet0 | Straight-through |
