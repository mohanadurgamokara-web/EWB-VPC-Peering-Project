# AWS VPC Peering Lab

Private connectivity between two VPCs in ap-southeast-2 (Sydney). By Mohana Durga Mokara, batch B-2.

## Architecture
```
Laptop --SSH--> IGW --> [ VPC A 10.10.0.0/16 ]                 [ VPC B 10.20.0.0/16 ]
                          public  10.10.1.0/24  bastion .1.10
                          private 10.10.2.0/24  app-a   .2.10 <==peering==> private 10.20.1.0/24 app-b .1.10
```

## Routes
| Route table | Routes besides local |
|---|---|
| A public | 0.0.0.0/0 to IGW, 10.20.0.0/16 to peering |
| A private | 10.20.0.0/16 to peering |
| B private | 10.10.0.0/16 to peering |

## Security group inbound rules
| Group | SSH 22 from | ICMP Echo Request from |
|---|---|---|
| bastion | admin IP (temporarily widened to a /23 during testing because the ISP IP kept changing) | none |
| app-a | 10.10.1.10/32 | 10.20.1.10/32 |
| app-b | 10.10.1.10/32 | 10.10.2.10/32 |

## Screenshots

**1. CloudTrail CreateSubnet: ewb-a-public (created as ewb-subnet-a1), 10.10.1.0/24**

![1](screenshots/01-cloudtrail-createsubnet-ewb-a-public-created.png)

**2. CloudTrail CreateSubnet: ewb-a-private (created as ewb-subnet-a2), 10.10.2.0/24**

![2](screenshots/02-cloudtrail-createsubnet-ewb-a-private-created.png)

**3. CloudTrail CreateSubnet: ewb-b-private, 10.20.1.0/24**

![3](screenshots/03-cloudtrail-createsubnet-ewb-b-private-10-20-1.png)

**4. ewb-igw-a attached to ewb-vpc-a**

![4](screenshots/04-ewb-igw-a-attached-to-ewb-vpc-a.png)

**5. Checkpoint 01 (before peering): ewb-rt-a-private has only the local route; associated with ewb-a-private**

![5](screenshots/05-checkpoint-01-before-peering-ewb-rt-a-private.png)

**6. Peering ewb-a-b-peer: Active, both VPC IDs and CIDRs**

![6](screenshots/06-peering-ewb-a-b-peer-active-both-vpc-ids-and.png)

**7. ewb-rt-a-public: local, 0.0.0.0/0 to IGW, 10.20.0.0/16 to peering; associated with ewb-a-public**

![7](screenshots/07-ewb-rt-a-public-local-0-0-0-0-0-to-igw-10-20.png)

**8. ewb-rt-a-private: local and 10.20.0.0/16 to peering; associated with ewb-a-private**

![8](screenshots/08-ewb-rt-a-private-local-and-10-20-0-0-16-to-pe.png)

**9. ewb-rt-b-private: local and 10.10.0.0/16 to peering; associated with ewb-b-private**

![9](screenshots/09-ewb-rt-b-private-local-and-10-10-0-0-16-to-pe.png)

**10. CloudTrail: bastion SG, SSH from a single /32 address (3 December)**

![10](screenshots/10-cloudtrail-bastion-sg-ssh-from-a-single-32-ad.png)

**11. CloudTrail: App-A SG rules**

![11](screenshots/11-cloudtrail-app-a-sg-rules.png)

**12. CloudTrail: App-B SG rules**

![12](screenshots/12-cloudtrail-app-b-sg-rules.png)

**13. All three instances running**

![13](screenshots/13-all-three-instances-running.png)

**14. Bastion: private 10.10.1.10, public 54.66.244.58**

![14](screenshots/14-bastion-private-10-10-1-10-public-54-66-244-5.png)

**15. CloudTrail RunInstances: ewb-bastion in ewb-a-public, associatePublicIpAddress = true**

![15](screenshots/15-cloudtrail-runinstances-ewb-bastion-in-ewb-a.png)

**16. CloudTrail RunInstances: ewb-app-a in ewb-a-private, associatePublicIpAddress = false (no public IP)**

![16](screenshots/16-cloudtrail-runinstances-ewb-app-a-in-ewb-a-pr.png)

**17. CloudTrail RunInstances: ewb-app-b in ewb-b-private, associatePublicIpAddress = false (no public IP)**

![17](screenshots/17-cloudtrail-runinstances-ewb-app-b-in-ewb-b-pr.png)

**18. Host App-A | Baseline ping to 10.20.1.10 before peering | Result: FAIL, 100% loss**

![18](screenshots/18-host-app-a-baseline-ping-to-10-20-1-10-before.png)

**19. Host App-A | Ping to 10.20.1.10 | Before peering: 100% loss; after peering and routes: SUCCESS, 0% loss**

![19](screenshots/19-host-app-a-ping-to-10-20-1-10-before-peering.png)

**20. Host laptop (WSL) | ssh ewb-app-b through the bastion | Result: reached 10.20.1.10 host key prompt, then logged in (next screenshot)**

![20](screenshots/20-host-laptop-wsl-ssh-ewb-app-b-through-the-bas.png)

**21. Host App-B (SSH through bastion) | hostname -I and ping to 10.10.2.10 | Result: SUCCESS, 0% loss**

![21](screenshots/21-host-app-b-ssh-through-bastion-hostname-i-and.png)

**22. Host App-A | Rule removed: 100% loss | Rule restored: 0% loss**

![22](screenshots/22-host-app-a-rule-removed-100-loss-rule-restore.png)

**23. CloudTrail: ICMP rule re-added to App-B SG from 10.10.2.10/32**

![23](screenshots/23-cloudtrail-icmp-rule-re-added-to-app-b-sg-fro.png)

**24. Peering delete dialog listing the three peering routes**

![24](screenshots/24-peering-delete-dialog-listing-the-three-peeri.png)

**25. All three instances terminated**

![25](screenshots/25-all-three-instances-terminated.png)

**26. No EBS volumes in the Region**

![26](screenshots/26-no-ebs-volumes-in-the-region.png)

**27. No Elastic IP addresses**

![27](screenshots/27-no-elastic-ip-addresses.png)

**28. No NAT gateways**

![28](screenshots/28-no-nat-gateways.png)

**29. CloudTrail: key pair, VPC and route table deletion events**

![29](screenshots/29-cloudtrail-key-pair-vpc-and-route-table-delet.png)

**30. Only the default VPC remains**

![30](screenshots/30-only-the-default-vpc-remains.png)

**31. Billing summary on console home, 5 December 2026: current month $0.00, credits remaining $120.00**

![31](screenshots/31-billing-summary-on-console-home-5-december-20.png)

## Learned
Peering needs routes on both sides and security group permission. Peering is not transitive and CIDRs must not overlap.

All lab resources were deleted after testing.
