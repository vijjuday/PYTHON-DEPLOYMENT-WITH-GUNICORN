STEP 1: Create VPC
Open AWS Console -> Search VPC -> Click Your VPCsClick Create VPCFill like this:javascriptName: my-vpc
IPv4 CIDR: 10.0.0.0/16
IPv6: No
Tenancy: DefaultClick Create VPCYour VPC is created.

STEP 2: Create Subnets
Go to VPC -> Subnets -> Create subnet
Subnet 1 - Public Subnet:javascriptVPC ID: Select my-vpc
Subnet name: public-subnet-1
Availability Zone: ap-south-1a
IPv4 CIDR: 10.0.1.0/24Click Add new subnet
Subnet 2 - Private Subnet:javascriptSubnet name: private-subnet-1
Availability Zone: ap-south-1b
IPv4 CIDR: 10.0.2.0/24Click Create subnet

STEP 3: Create Internet Gateway
Go to VPC -> Internet Gateways -> Create internet gatewayFill like this:javascriptName: my-igwClick Create internet gatewaySelect my-igw -> Actions -> Attach to VPCSelect my-vpc -> Click Attach internet gatewayInternet Gateway is now attached to your VPC.

STEP 4: Enable Auto-Assign Public IP for Public SubnetGo to VPC -> Subnets -> Select public-subnet-1Click Actions -> Edit subnet settingsCheck: Enable auto-assign public IPv4 addressClick SaveDo not do this for Private Subnet.

STEP 5: Create Public Route Table
Go to VPC -> Route Tables -> Create route tableFill like this:javascriptName: public-rt
VPC: my-vpcClick Create route tableOpen public-rt -> Click Routes tab -> Edit routesClick Add route and fill:javascriptDestination: 0.0.0.0/0
Target: Internet Gateway -> Select my-igwClick Save changesNow click Subnet associations tab -> Edit subnet associationsSelect public-subnet-1 -> Click Save associations

STEP 6: Create Private Route Table
Go to VPC -> Route Tables -> Create route tableFill like this:javascriptName: private-rt
VPC: my-vpcClick Create route tableOpen private-rt -> Subnet associations -> Edit subnet associationsSelect private-subnet-1 -> Click Save associationsDo not add any Internet Gateway route to Private Route Table.

STEP 7: Launch EC2 in Your VPC
Go to EC2 -> Launch InstanceName: flask-serverOS: Amazon LinuxIn Network settings, click Edit and fill:javascriptVPC: my-vpc
Subnet: public-subnet-1
Auto-assign public IP: Enable
Security Group: Create new
    - Allow SSH - Port 22
    - Allow Custom TCP - Port 5000 - Source 0.0.0.0/0Click Launch Instance

FINAL CHECKjavascriptVPC: my-vpc - 10.0.0.0/16
Public Subnet: 10.0.1.0/24 - ap-south-1a
Private Subnet: 10.0.2.0/24 - ap-south-1b
Internet Gateway: my-igw - Attached to my-vpc
Public Route Table: 0.0.0.0/0 -> my-igw
EC2: In Public SubnetSetup Complete.
Tell me which step you are on now, I will guide you from there.

created by UDAY