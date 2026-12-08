# Step-by-Step Walkthrough: VPC Traffic Flow & Security

This walkthrough covers building a custom **Amazon VPC** from scratch and securing network traffic using **Route Tables**, **Security Groups**, and **Network ACLs**.

---

## Step 1: Setting Up VPC Basics

### 1.1 Open the VPC Dashboard & Inspect Default VPC

1. Log in to the AWS Management Console, select your closest region (**Frankfurt `eu-central-1`**), search for **VPC**, and open **Your VPCs**.
2. Inspect the pre-created **Default VPC** (`vpc-00b5604475b1627aa`), then click **Create VPC** to build a dedicated isolated network.

![VPC Search Bar](images/searchBar.png)

![Default VPC](images/defaultVPC.png)

---

### 1.2 Create the Custom VPC

1. Choose **VPC only**.
2. Configure the VPC settings:
   - **Name tag:** `MyNetworkingProject2`
   - **IPv4 CIDR block:** `IPv4 CIDR manual input` → `10.0.0.0/16`
3. Click **Create VPC** and confirm its state is **Available**.

![Create VPC](images/CreateVPC.png)

![Created VPC](images/OurVPC.png)

---

### 1.3 Create a Public Subnet & Enable Auto-Assign Public IPv4

1. Open **Subnets** in the left menu (showing the 3 default subnets) and click **Create subnet**.

![Subnets Tab](images/SubnetsTab.png)

2. Configure the subnet settings:
   - **VPC ID:** `MyNetworkingProject2` (`10.0.0.0/16`)
   - **Subnet name:** `NetworkProject2PublicSubnet1`
   - **Availability Zone:** `eu-central-1a`
   - **IPv4 subnet CIDR block:** `10.0.1.0/24`
3. Click **Create subnet**.

![Create Subnet](images/CreateSubnet.png)

![Created Subnet](images/OurSubnet.png)

4. Select **`NetworkProject2PublicSubnet1`** → **Actions** → **Edit subnet settings**.
5. Check **Enable auto-assign public IPv4 address** so any EC2 instance launched into this subnet automatically receives a public IPv4 address, then click **Save**.

![Edit Subnet Settings Menu](images/EditSubnetSettings.png)

![Auto-Assign Public IPv4 Settings](images/EditingSettings.png)

---

### 1.4 Create & Attach an Internet Gateway

1. Navigate to **Internet gateways** and click **Create internet gateway**.
2. Name it **`MyNetworkProject2IG`** and click **Create internet gateway** (initial state: `Detached`).
3. Select **`MyNetworkProject2IG`** → **Actions** → **Attach to VPC**, select **`MyNetworkingProject2`**, and click **Attach internet gateway**.

![Create Internet Gateway](images/IG.png)

![Attach Internet Gateway to VPC](images/attachingIGtoVPC.png)

![Internet Gateway Attached](images/IGAttached.png)

---

## Step 2: Configuring the Route Table

Even with an Internet Gateway attached, subnet resources cannot reach the internet without a route directing outbound external traffic to the IGW.

1. Open **Route tables** in the left navigation pane and select the main route table associated with **`MyNetworkingProject2`** (`rtb-08ba36b1ae2daeb2d`).
2. Click **Edit routes** → **Add route**:
   - **Destination:** `0.0.0.0/0` (all external IPv4 traffic)
   - **Target:** `Internet Gateway` → **`MyNetworkProject2IG`** (`igw-0419a041fcba7d40d`)
3. Click **Save changes** and verify both `0.0.0.0/0` (`igw-0419a041fcba7d40d`) and `10.0.0.0/16` (`local`) show **Active**.

![Edit Routes](images/editing%20routes.png)

![Active Routes](images/Routes.png)

---

## Step 3: Creating a Security Group (Resource-Level Firewall)

Security Groups act as stateful virtual firewalls at the resource/instance level.

1. Navigate to **Security groups** in the left menu and click **Create security group**.
2. Configure basic details:
   - **Security group name:** `MyNetworkProject2SecGroup`
   - **Description:** `Sec groupd for my 2-d Network project`
   - **VPC:** `MyNetworkingProject2`
3. Under **Inbound rules**, add a rule allowing **HTTP (`TCP`, Port `80`)** from **Anywhere-IPv4 (`0.0.0.0/0`)**.
4. Keep the default **Outbound rule** allowing **All traffic** to `0.0.0.0/0` and click **Create security group**.

![Create Security Group](images/SecGroup.png)

![Created Security Group](images/CreatedSecGroup.png)

---

## Step 4: Creating & Associating a Custom Network ACL (Subnet-Level Firewall)

Network ACLs provide a second, stateless layer of defense at the subnet boundary. Unlike the default NACL, custom NACLs deny all inbound and outbound traffic by default until explicit allow rules are added.

### 4.1 Create the Custom Network ACL

1. Navigate to **Network ACLs** and click **Create network ACL**.
2. Name it **`MyNetworkProject2NetworkACL`**, select **`MyNetworkingProject2`**, and click **Create network ACL**.

![Create Network ACL](images/CreatingNetworkACL.png)

![Default Deny Rules on Custom NACL](images/NewNetworkACL.png)

---

### 4.2 Add Inbound & Outbound Allow Rules

1. Select **`MyNetworkProject2NetworkACL`** → **Inbound rules** → **Edit inbound rules**.
2. Click **Add new rule**:
   - **Rule number:** `100`
   - **Type:** `All traffic`
   - **Source:** `0.0.0.0/0`
   - **Allow/Deny:** `Allow`
3. Click **Save changes**, then repeat the exact same `Rule 100` (`All traffic`, `0.0.0.0/0`, `Allow`) under **Outbound rules**.

![Edit Inbound Rules](images/EditingRules.png)

---

### 4.3 Associate the Custom NACL with the Public Subnet

1. Open the **Subnet associations** tab for **`MyNetworkProject2NetworkACL`** and click **Edit subnet associations**.
2. Check **`NetworkProject2PublicSubnet1`** (`10.0.1.0/24`) and click **Save changes**.

![Subnet Associations Tab](images/subnetAssociation.png)

![Edit Subnet Associations](images/EditSubnetAssosiation.png)

![Associated Subnet Confirmed](images/Associated.png)
