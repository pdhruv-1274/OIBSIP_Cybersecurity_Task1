# Task 1 - Basic Network Scanning with Nmap

## Objective

Perform a network scan using Nmap to identify open ports and services running on a system.

## Tools Used

* Nmap
* Windows Command Prompt

## Target

127.0.0.1 (Localhost)

## Command Used

```bash
nmap -sV 127.0.0.1
```

## Scan Results

The scan identified open ports and running services on the target machine.

### Open Ports Found

#### Port 135/TCP

Service: MSRPC

Purpose:
Used for Microsoft Remote Procedure Calls (RPC), allowing communication between software components on Windows systems.

#### Port 445/TCP

Service: Microsoft-DS

Purpose:
Used for SMB (Server Message Block) services such as file sharing, printer sharing, and network communication.

#### Port 1434/TCP

Service: Microsoft SQL Server

Purpose:
Used by Microsoft SQL Server services for database-related communication.

## Findings

The Nmap scan successfully identified active ports and services running on the localhost system. The scan revealed Windows RPC services, SMB file sharing services, and Microsoft SQL Server-related services.

## Screenshots

Screenshots of the command execution and scan results are included in the screenshots folder.

## Conclusion

Nmap is a powerful network reconnaissance tool used to discover open ports and identify running services. Understanding exposed services helps security professionals assess system exposure, identify potential attack surfaces, and improve overall security posture.
