# FMNH internal DAMS and Public Portal for Museum Media

Welcome!  This `dams-netx` repo contains information about development related to the FMNH Public Portal for media, internal DAMS, and EMu-NetX integration.

For details, see:

## 1. Public Portal
Site URL: https://dams.fieldmuseum.tech/portals/museum-media
- [Public Portal FAQ for FMNH staff](https://github.com/fieldmuseum/dams-netx/wiki/PROJECT:-Public-Portal)
- [Portal How-to for in-house FMNH staff](https://docs.google.com/document/d/1K5QC_7d8A6FzL6qWDsCphrhHKkiMbyuiKJPAToowTJY/edit#heading=h.ij7unzq98ri4)
- [Portal Help for external users](https://dams.fieldmuseum.tech/portals/museum-media/#page/help)

## 2. FMNH Internal DAMS
Site URL: https://dams.fieldmuseum.tech
- [Internal DAMS How-to for FMNH staff](https://docs.google.com/document/d/1K5QC_7d8A6FzL6qWDsCphrhHKkiMbyuiKJPAToowTJY/edit#heading=h.upho2i9ocdfa)
- [Managing FMNH Media](https://docs.google.com/presentation/d/1KIWYdbb74KUrzUO8ZAKtXDQkE1yCZx63/) (slides)

## 3. NetX / EMu integration
- [Timeline of FMNH NetX development](https://github.com/fieldmuseum/dams-netx/wiki/FMNH-NetX-and-dams%E2%80%90netx)

---
## NetX Server Specifications

Web Servers (qty 4)
- 6 vCPU
- 24GB RAM
- Shared storage to Synology File Server. NFS mounted

Database Server (qty 1)
- 8 vCPU
- 32GB RAM
- 256GB Disk for database

Solr Server (qty 1)
- 6 vCPU
- 24GB RAM
- 128GB Disk

Load Balancer (qty 1)
- 2 vCPU
- 8GB RAM
