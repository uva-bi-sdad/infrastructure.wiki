---
title: "Create Permission Groups on Rivanna"
author: "Aaron Schroeder"
date: "10/15/2019"
output: 
  html_document: 
    keep_md: yes
---



## 1. Create Group in MyGroups

### Make sure that admins are also part of the users groups

## 2. Create Allocation Request - again with the same users

### Link: https://www.rc.virginia.edu/userinfo/rivanna/allocations/
### In the notes section specify that the group is for enforcing access controls under BII

## 3. SSH into Rivanna and Create Group with newgrp (because of NFS 16 group problem)

### a. Start Cisco AnyConnect VPN Connection
### b. SSH into Rivanna

```bash
ssh <yourpid>@rivanna.hpc.virginia.edu
```

### c. Enter the following command to create the new group

```bash
newgrp <the_name_of_the_group>
```

## 4. Assign the Group to Appropriate Directories

```bash
chown -R :<the_name_of_the_group> <a_directory>  #(don't foget the colon)
```
