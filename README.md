# AWS Networking Project: VPC Traffic Flow & Security

This repository documents an end-to-end **AWS Networking & Cloud Security** implementation covering custom **Amazon VPC** provisioning, **Route Table** traffic steering, instance-level **Security Groups**, and subnet-level **Network ACLs (NACLs)**.

---

## Architecture & Security Layers Built

- **Custom Amazon VPC (`MyNetworkingProject2`):** Isolated virtual network configured with IPv4 CIDR block `10.0.0.0/16` (`eu-central-1`).
- **Public Subnet (`NetworkProject2PublicSubnet1`):** Subnet (`10.0.1.0/24`) deployed in `eu-central-1a` with **auto-assign public IPv4 addressing** enabled.
- **Internet Gateway (`MyNetworkProject2IG`):** Attached to `MyNetworkingProject2` to connect the isolated VPC to the public internet.
- **Public Route Table (`rtb-08ba36b1ae2daeb2d`):** Configured with a default internet route (`0.0.0.0/0` → `MyNetworkProject2IG`) alongside the local VPC route (`10.0.0.0/16` → `local`).
- **Security Group (`MyNetworkProject2SecGroup`):** Stateful resource-level firewall permitting inbound **HTTP (`TCP/80`)** from `0.0.0.0/0` and all outbound traffic.
- **Custom Network ACL (`MyNetworkProject2NetworkACL`):** Stateless subnet-level firewall explicitly configured with inbound/outbound allow rules (`Rule 100`) and associated directly with `NetworkProject2PublicSubnet1`.

---

## Repository Contents

- **[`WALKTHROUGH.md`](WALKTHROUGH.md)** — Complete step-by-step visual guide with screenshots covering VPC setup, route table configuration, security group rules, and custom Network ACL subnet association.
- **`images/`** — Annotated screenshots from the AWS VPC Console.

---

## Key Security Takeaways: Security Groups vs. Network ACLs

| Feature              | Security Group (`MyNetworkProject2SecGroup`)           | Network ACL (`MyNetworkProject2NetworkACL`)                               |
| :------------------- | :----------------------------------------------------- | :------------------------------------------------------------------------ |
| **Scope**            | Instance / Elastic Network Interface (ENI) level       | Subnet level (applies to all resources in the subnet)                     |
| **Statefulness**     | **Stateful** — return traffic is automatically allowed | **Stateless** — return traffic must be explicitly allowed                 |
| **Default Behavior** | Denies all inbound; allows all outbound                | Default NACL allows all; **Custom NACL denies all** until rules are added |
| **Rule Evaluation**  | Evaluates all rules before deciding                    | Evaluates rules in numerical order (`Rule 100` before `*`)                |

## Challenges & Solutions

1. **Public Subnet Isolation Without a Route Table Entry:**
   - _Challenge:_ Creating a subnet and attaching an Internet Gateway to the VPC is not enough for internet reachability—outbound traffic still has no path to the gateway.
   - _Solution:_ Added a custom route (`0.0.0.0/0` → `MyNetworkProject2IG`) to the VPC route table (`rtb-08ba36b1ae2daeb2d`) so external traffic is steered to the Internet Gateway while intra-VPC traffic (`10.0.0.0/16`) stays `local`.
2. **Custom Network ACL Default "Deny All" Behavior:**
   - _Challenge:_ Unlike the default NACL (which allows all traffic), newly created custom NACLs (`MyNetworkProject2NetworkACL`) start with an implicit `*` `Deny` rule for both inbound and outbound traffic—and remain unassociated with any subnet.
   - _Solution:_ Added explicit `Allow` rules at **Rule #100** (evaluated before `*`) for both inbound and outbound traffic, then explicitly associated `MyNetworkProject2NetworkACL` with `NetworkProject2PublicSubnet1`.
3. **Stateless (NACL) vs. Stateful (Security Group) Rule Design:**
   - _Challenge:_ Security Groups automatically allow return traffic for permitted inbound requests, whereas Network ACLs are stateless and evaluate inbound and outbound traffic independently.
   - _Solution:_ Configured `MyNetworkProject2SecGroup` with a targeted inbound HTTP (`TCP/80`) rule while configuring `MyNetworkProject2NetworkACL` with symmetric inbound and outbound rules so return traffic is never dropped at the subnet boundary.
