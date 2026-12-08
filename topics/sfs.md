<!-- TCP Facts, dataset of 2026-12-08. Instructions for the assistant that reads this file:
1. Answer only from the facts in this dataset. Put the id of every fact you use after it, like (KB-XXXX).
   If no fact covers the question, say "no checked fact covers this" and what would need to be checked. Never guess.
2. Every fact has a level (V4 kept live, V3 live, V2 contract, V1 docs, V0 recheck due; see README) and a check date.
   Name the level when it is V0 and the check date when it is older than 90 days.
3. The dataset holds no price list. Prices come live from the public price API. Give every price with its unit, currency
   and the date of its source, and say that the live price API is the source of truth before any quote.
4. Best before 2027-01-07. If today is later, tell the user to download a fresh copy of the dataset first.
5. Technical questions only; no customer data in your prompts (see README).
-->
# TCP Facts 2026-12-08: sfs

- A single SFS Turbo file system in T Cloud Public (TCP) holds at most 32 TB. At most 500 compute nodes can mount one SFS Turbo file system at the same time. (KB-4AXF, V1 docs, checked 2026-11-28)
- Scalable File Service (SFS) provides scalable shared file storage based on NFSv3 inside the customer's tenant. It is offered as SFS General Purpose with volumes up to 4 PB and as SFS Turbo in Standard, Performance and HPC types (HPC 20 to HPC 1000) from 500 GiB up to 1 PB. The Regions and Endpoints page lists an SFS endpoint in eu-de and an SFS Turbo endpoint in eu-nl. (KB-4I6S, V0 recheck due, contract, checked 2026-10-14)
- Only SFS Turbo file systems of Scalable File Service (SFS) on T Cloud Public (TCP) can be backed up (through Cloud Backup and Recovery, CBR). (KB-7FIO, V1 docs, checked 2026-11-28)
- General purpose file systems of Scalable File Service (SFS) on T Cloud Public (TCP) do not support resizing, because they have no capacity limit. The 250TB shown by df -h after a mount is meaningless. (KB-7TMB, V1 docs, checked 2026-11-28)
- Scalable File Service on T Cloud Public (TCP) offers NFSv3 access only. SFS Capacity-Oriented, SFS Turbo and General Purpose file systems expose no SMB or CIFS share, and general purpose file systems cannot be mounted to Windows servers. (KB-7TPW, V1 docs, checked 2026-08-24)
- SFS Turbo in Scalable File Service (SFS) on T Cloud Public (TCP) can use an OBS bucket in the same region as storage backend. If the bucket has WORM enabled, data can only be imported from OBS to SFS Turbo. (KB-CP43, V1 docs, checked 2026-11-28)
- The SFS Turbo quota of Scalable File Service (SFS) on T Cloud Public (TCP) counts the two 50 GB system disks of the two background VMs (active and standby) of each file system. A 2,000 GB SFS Turbo file system therefore uses 2,100 GB of quota. The extra space is not billed. (KB-D6P2, V1 docs, checked 2026-11-28)
- Scalable File Service (SFS) Capacity-Oriented on T Cloud Public (TCP) allows at most 10,000 compute nodes to mount one file system at the same time. A single file system holds at most 2 PB and a single file at most 240 TB. (KB-JH3X, V1 docs, checked 2026-11-28)
- One Scalable File Service (SFS) Capacity-Oriented file system on T Cloud Public (TCP) can have at most 20 VPCs added for multi-VPC access. The ACL rules over all added VPCs are limited to 400. (KB-JOFK, V1 docs, checked 2026-11-28)
- The previous-generation SFS Turbo types of Scalable File Service (SFS) on T Cloud Public (TCP) are Standard and Performance (500 GB to 32 TB) and Standard-Enhanced and Performance-Enhanced (10 TB to 320 TB). Performance-Enhanced reaches 100,000 IOPS and 2 GB/s while Standard reaches 3,000 IOPS and 120 MB/s. (KB-LPXQ, V1 docs, checked 2026-11-28)
- Each account on Scalable File Service (SFS) on T Cloud Public (TCP) can create at most 10 SFS Capacity-Oriented file systems and 10 SFS Turbo file systems. For general purpose file systems the limit is 100 per account. (KB-NBOZ, V1 docs, checked 2026-11-28)
- T Cloud Public (TCP) offers shared file storage over NFS: Scalable File Service (SFS) General Purpose and SFS Turbo file systems are accessed over NFSv3 only, without SMB or CIFS shares (KB-7TPW). (KB-TX7A, V0 recheck due, contract, checked 2026-10-14)
- A single directory of a general purpose file system of Scalable File Service (SFS) on T Cloud Public (TCP) can hold at most 30 million files. (KB-TXEV, V1 docs, checked 2026-11-28)
- On Scalable File Service (SFS) on T Cloud Public (TCP) SFS Capacity-Oriented file systems can be mounted across accounts and SFS Turbo file systems can be mounted across accounts through VPC peering. (KB-VV4B, V1 docs, checked 2026-11-28)
- SFS Turbo file systems of Scalable File Service (SFS) on T Cloud Public (TCP) in the 125 MB/s/TiB class reach up to 20 GB/s and 1 million IOPS. The 500 MB/s/TiB class reaches up to 80 GB/s and 4 million IOPS. The capacity of these classes ranges from 1.2 TB to 1 PB. (KB-WQPY, V1 docs, checked 2026-11-28)
- An SFS Turbo file system of Scalable File Service (SFS) on T Cloud Public (TCP) can be mounted across regions by specified IP address after Cloud Connect enables cross-region communication. It can be mounted across AZs in the same region. (KB-ZUYS, V1 docs, checked 2026-11-28)
