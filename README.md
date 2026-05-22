# Authentication Protocol Simulator - NTLM & Kerberos

This repository features an interactive web-based simulator visualizing and breaking down Windows Active Directory authentication protocols (NTLM and Kerberos).

## Overview
Understanding Windows authentication is foundational for Active Directory security and penetration testing. This tool allows you to walk step-by-step through network authentications to visualize what data is passing across the wire, how credentials and hashes are utilized, and exactly where vulnerabilities lie for both defensive engineering and offensive operations.

### Included Simulators:
- **NTLM Authentication**
- **Kerberos Authentication (AS-REQ/REP, TGS-REQ/REP, AP-REQ)**

## Features
- **Interactive Topology:** Visualizes the Client, Application Server, and Domain Controller directly in your browser.
- **Protocol Explorer:** Step-by-step navigation of the complex authentication sequences.
- **Data Inspection:** Inspect the "under the hood" cryptographic keys used at every tier to validate session integrity.

## Usage
Simply load `index.html` in your browser. Use the timeline controls to walk back and forth through the various protocol phases or switch modes directly from the top interface!