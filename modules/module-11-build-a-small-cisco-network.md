# Module 11 – Build a Small Cisco Network

> **Course:** Networking Devices and Initial Configuration  
> **Goal:** Build and configure a small Cisco network, secure its devices, and verify connectivity.

## Contents

- [11.0 Introduction](#110-introduction)
- [11.1 Basic Switch Configuration](#111-basic-switch-configuration)
- [11.2 Configure Initial Router Settings](#112-configure-initial-router-settings)
- [11.3 Secure the Devices](#113-secure-the-devices)
- [11.4 Configure the Default Gateway](#114-configure-the-default-gateway)
- [Packet Tracer labs](#packet-tracer-labs)
- [Quick command reference](#quick-command-reference)
- [Revision checklist](#revision-checklist)
- [Module progress](#module-progress)

---

## 11.0 Introduction

This module focuses on building a small network with end devices, switches, and a router. The devices need basic configuration, secure access, correct IP addressing, and a way to communicate with devices on other networks.

By the end of the module, I should be able to:

- Configure the initial settings on a Cisco switch.
- Configure the initial settings on a router.
- Secure local and remote management access.
- Configure SSH for encrypted remote management.
- Configure default gateways on hosts and Layer 2 switches.
- Test connectivity and troubleshoot addressing problems.

## 11.1 Basic Switch Configuration

### What needs to be configured?

A Cisco switch can forward Ethernet frames without an IP address. A Layer 2 switch learns source MAC addresses and uses its MAC address table to forward frames out of the correct ports.

An IP address is only needed when the switch must be managed over the network, for example through SSH, Telnet, or another supported management service. The management IP address is configured on a **Switch Virtual Interface (SVI)**, not on a normal physical switch port.

A basic switch setup commonly includes:

1. A hostname so the device is easy to identify.
2. Passwords for console, remote access, and privileged EXEC access.
3. A warning banner.
4. A management SVI with an IP address and subnet mask.
5. A default gateway if the switch must be managed from another IP network.
6. Saving the configuration.

### Switch configuration example

The following is a general example. Replace the sample values with the values from the lab addressing table.

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# enable secret class
S1(config)# line console 0
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# exit
S1(config)# line vty 0 15
S1(config-line)# password cisco
S1(config-line)# login
S1(config-line)# exit
S1(config)# service password-encryption
S1(config)# banner motd #No unauthorized access allowed!#
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.20 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)# end
S1# copy running-config startup-config
```

**Important commands:**

| Command | Purpose |
|---|---|
| `hostname S1` | Sets the switch name. |
| `enable secret class` | Protects privileged EXEC mode. |
| `line console 0` | Opens console-line configuration. |
| `line vty 0 15` | Opens the switch's VTY remote-access lines. |
| `login` | Makes the line request its configured line password. |
| `service password-encryption` | Obscures plaintext line passwords in the configuration. |
| `banner motd` | Displays a message when someone connects. |
| `interface vlan 1` | Enters the VLAN 1 SVI configuration. |
| `ip address` | Assigns the SVI's management IP address and mask. |
| `no shutdown` | Administratively enables the SVI. |
| `copy running-config startup-config` | Saves the configuration to NVRAM. |

### Switch Virtual Interface (SVI)

An SVI is a virtual Layer 3 interface associated with a VLAN. The default SVI is for **VLAN 1**. It provides an IP interface that can be used to manage the switch.

Example:

```cisco
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.253 255.255.255.0
S1(config-if)# no shutdown
```

Check the interface:

```cisco
S1# show ip interface brief
```

The course example shows VLAN 1 with the assigned IP address and a status/protocol of `up/up` after it becomes active.

**Remember:** The SVI is for management. The switch's normal Layer 2 forwarding does not depend on the SVI having an IP address.

## 11.2 Configure Initial Router Settings

A router needs a hostname, protected access to its CLI, and a saved configuration. Its physical interfaces also need the correct IP addressing and must be enabled before they can carry traffic.

### Seven initial configuration tasks

1. Configure the device name.
2. Secure privileged EXEC mode.
3. Secure user EXEC mode through the console.
4. Secure remote access through VTY lines.
5. Encrypt plaintext line passwords in the configuration.
6. Display a legal warning banner.
7. Save the configuration.

### General router configuration example

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# enable secret class
R1(config)# line console 0
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# exit
R1(config)# line vty 0 4
R1(config-line)# password cisco
R1(config-line)# login
R1(config-line)# transport input ssh telnet
R1(config-line)# exit
R1(config)# service password-encryption
R1(config)# banner motd #WARNING: Unauthorized access is prohibited!#
R1(config)# end
R1# copy running-config startup-config
```

This is the course's general example. The exact VTY line range and allowed remote protocols depend on the device and lab requirements. The router example uses VTY lines `0 4`; the switch examples in this module use `0 15`.

### Activating a router interface

Select the correct physical interface, assign its IP address and subnet mask, and enable it:

```cisco
R1> enable
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.10.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ip interface brief
```

Use the actual interface name and addressing from the topology or addressing table. `no shutdown` removes the administrative shutdown state; `show ip interface brief` helps verify the interface status.

### Running configuration vs startup configuration

- **Running configuration:** The current configuration held in RAM.
- **Startup configuration:** The saved configuration held in NVRAM and loaded when the device starts.

Save changes with:

```cisco
copy running-config startup-config
```

If `show startup-config` reports that the startup configuration is not present, the configuration has not yet been saved to NVRAM.

## 11.3 Secure the Devices

### Password recommendations

The course recommends using passwords that are at least eight characters long, preferably ten or more. A strong password should be difficult to guess and should combine different character types where allowed. Avoid common words, simple sequences, repeated characters, usernames, names, birthdays, and other personal information. A longer passphrase can be easier to remember and harder to guess.

Do not leave passwords in obvious places.

### The different access methods

| Access method | IOS configuration | What it protects |
|---|---|---|
| Privileged EXEC | `enable secret password` | Access to privileged EXEC mode (`#`). |
| Console | `line console 0`, then `password password` and `login` | Local access through the console port. |
| VTY | `line vty ...`, then the required authentication commands | Remote CLI access over the network. |

`login` tells IOS to request the password configured on that line. For SSH using a local user database, use `login local` instead.

### Plaintext password encryption

```cisco
service password-encryption
```

This global configuration command obscures line passwords that would otherwise appear in plaintext in the configuration. It applies to passwords already configured and to plaintext line passwords configured later. It is not a substitute for using strong secrets or SSH.

`enable secret` is used separately to protect privileged EXEC mode.

### Telnet vs SSH

- **Telnet** does not encrypt the management session. Usernames and passwords are sent in plaintext.
- **SSH** encrypts the remote management session and is the preferred method.

### Enabling SSH on a switch

Before configuring SSH, the switch needs a hostname and working IP connectivity. The basic process is:

1. Check SSH support with `show ip ssh`.
2. Configure an IP domain name.
3. Generate an RSA key pair.
4. Create a local username with a secret password.
5. Configure the VTY lines to use local authentication and accept SSH only.
6. Enable SSH version 2.

Example:

```cisco
S1> enable
S1# configure terminal
S1(config)# ip domain-name cisco.com
S1(config)# crypto key generate rsa
# Enter 1024 when prompted for the modulus size in this lab example.
S1(config)# username admin secret ccna
S1(config)# line vty 0 15
S1(config-line)# transport input ssh
S1(config-line)# login local
S1(config-line)# exit
S1(config)# ip ssh version 2
S1(config)# end
S1# show ip ssh
S1# show ssh
```

The RSA key-generation command may ask for the key modulus size. The course example uses 1024 bits. The domain name and username shown here are example values; use the values required by the activity.

**What the important SSH commands do:**

| Command | Purpose |
|---|---|
| `ip domain-name cisco.com` | Sets the domain name used when generating the key name. |
| `crypto key generate rsa` | Generates the RSA key pair and enables the SSH server. |
| `username admin secret ccna` | Creates a local account with a secret password. |
| `line vty 0 15` | Selects the switch's remote-access lines. |
| `login local` | Uses the local username database to authenticate. |
| `transport input ssh` | Allows SSH as the incoming remote-access protocol. |
| `ip ssh version 2` | Enables SSH version 2. |
| `show ip ssh` | Displays SSH version and configuration information. |
| `show ssh` | Displays active SSH connections. |

## 11.4 Configure the Default Gateway

### Default gateway on a host

A host uses its default gateway when it needs to send a packet to a destination on a **different IP network**. The default gateway is normally the IP address of the router interface connected to the host's local network.

The host and its default gateway interface must belong to the same IP network.

- **Destination on the same network:** The host sends traffic directly through the local switch. It does not send the packet to its default gateway.
- **Destination on another network:** The host sends the packet to its default gateway. The router then checks its routing table and forwards the packet toward the destination network.

For example, if R1 connects `192.168.10.0/24` and `192.168.11.0/24`, hosts in the first network use R1's `192.168.10.1` interface as their gateway. Hosts in the second network use R1's `192.168.11.1` interface.

### Default gateway on a Layer 2 switch

A Layer 2 switch does not need an IP address to perform normal switching. To manage it over the network, configure an SVI with an IP address and subnet mask. To manage it from another IP network, also configure a default gateway:

```cisco
S1(config)# ip default-gateway 192.168.10.1
```

The address must be the IP address of the router interface on the same local network as the switch's management SVI.

**Remember:** A host's default gateway is configured in the host's IP settings. A switch's default gateway is configured in IOS with `ip default-gateway`.

---

## Packet Tracer labs

The labs below are documented from the supplied Cisco activity text files. Commands and addressing are reproduced as lab values or clearly identified examples. Where a screenshot or result has not been supplied, the notes describe the task and verification method rather than claiming an unverified result.

### Lab 1 – Implement Basic Connectivity

**Objective:** Configure two switches and two PCs on one LAN, then verify connectivity.

#### Addressing table

| Device | Interface | IPv4 address | Subnet mask |
|---|---|---:|---:|
| S1 | VLAN 1 | `192.168.1.253` | `255.255.255.0` |
| S2 | VLAN 1 | `192.168.1.254` | `255.255.255.0` |
| PC1 | NIC | `192.168.1.1` | `255.255.255.0` |
| PC2 | NIC | `192.168.1.2` | `255.255.255.0` |

#### What the lab asks me to do

1. Configure S1's hostname as `S1`.
2. Configure VLAN 1 on S1 with `192.168.1.253/24` and enable the SVI.
3. Save the S1 configuration and verify it with `show ip interface brief`.
4. Configure S2's hostname as `S2` and its VLAN 1 SVI as `192.168.1.254/24`.
5. Save and verify S2.
6. Configure PC1 and PC2 with their addresses and subnet masks in **Desktop > IP Configuration**.
7. Use `ping` from the PCs and switches to test connectivity.

#### Example configuration for S1

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname S1
S1(config)# interface vlan 1
S1(config-if)# ip address 192.168.1.253 255.255.255.0
S1(config-if)# no shutdown
S1(config-if)# end
S1# copy running-config startup-config
S1# show ip interface brief
```

Configure S2 in the same way, using hostname `S2` and address `192.168.1.254`.

#### Verification

From PC1, test S1, S2, and PC2. Repeat from PC2. The lab also asks for pings from S1 and S2 to the other network devices.

Example:

```text
PC> ping 192.168.1.253
PC> ping 192.168.1.254
PC> ping 192.168.1.2
```

A successful ping response confirms IP connectivity to the destination. The lab notes that a first ping may show 80%; retrying can result in 100% after address resolution has completed.

**Concept learned:** Switches forward frames using MAC addresses, but an SVI IP address lets an administrator reach the switch remotely.

### Lab 2 – Configure Initial Router Settings

**Objective:** Inspect the router's default configuration, apply initial settings to R1, verify them, and save the running configuration.

#### What the lab asks me to do

1. Connect the PC to R1 using a console cable and open **Desktop > Terminal**.
2. Enter privileged EXEC mode and inspect `show running-config`.
3. Inspect `show startup-config`. The supplied activity shows `startup-config is not present`, because the configuration has not yet been saved to NVRAM.
4. Configure R1's hostname.
5. Configure the MOTD message: `Unauthorized access is strictly prohibited.`
6. Encrypt plaintext passwords in the configuration.
7. Set the privileged EXEC secret to `itsasecret` and the console password to `letmein`.
8. Verify the settings and test the console login.
9. Save the running configuration to NVRAM.

#### Configuration for this activity

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# enable secret itsasecret
R1(config)# line console 0
R1(config-line)# password letmein
R1(config-line)# login
R1(config-line)# exit
R1(config)# service password-encryption
R1(config)# banner motd #Unauthorized access is strictly prohibited.#
R1(config)# end
R1# show running-config
R1# copy running-config startup-config
```

The activity's required credentials are specific to this Packet Tracer lab. They are example lab credentials, not recommendations for a real network.

#### Verification

- Use `show running-config` to inspect the configured hostname, banner, and password settings.
- Exit the console session and reconnect. The MOTD banner should appear and the console should request the password `letmein`.
- Enter `enable` and use the privileged EXEC secret `itsasecret`.
- Save with `copy running-config startup-config`.
- `show startup-config` can be used to inspect the saved configuration.

**Concept learned:** `login` makes the console line request its configured password. `service password-encryption` obscures plaintext line passwords in the configuration. `enable secret` protects privileged EXEC mode.

### Lab 3 – Configure SSH

**Objective:** Replace Telnet remote management with SSH on switch S1.

#### Addressing table

| Device | Interface | IPv4 address | Subnet mask |
|---|---|---:|---:|
| S1 | VLAN 1 | `10.10.10.2` | `255.255.255.0` |
| PC1 | NIC | `10.10.10.10` | `255.255.255.0` |

#### What the lab asks me to do

1. From PC1, connect to S1 with Telnet using the initial lab password `cisco`.
2. Save the starting switch configuration.
3. Inspect the configuration and note that some passwords appear in plaintext.
4. Enable `service password-encryption` and verify the displayed passwords are obscured.
5. Set the domain name to `netacad.pka`.
6. Generate a 1024-bit RSA key pair.
7. Create the local administrator account.
8. Configure the VTY lines to use the local user database and accept SSH only.
9. Remove the old VTY line password.
10. Verify that Telnet access fails and SSH access works. Then save the configuration.

#### Configuration shown in the lab

```cisco
S1> enable
S1# configure terminal
S1(config)# service password-encryption
S1(config)# ip domain-name netacad.pka
S1(config)# crypto key generate rsa
# Enter 1024 when prompted for the modulus size.
S1(config)# username administrator secret cisco
S1(config)# line vty 0 15
S1(config-line)# login local
S1(config-line)# transport input ssh
S1(config-line)# no password cisco
S1(config-line)# end
S1# copy running-config startup-config
```

#### Verification

- Telnet to `10.10.10.2` should no longer be accepted after the VTY lines are restricted to SSH.
- From PC1, use SSH with the local username. The Packet Tracer command format is:

```text
ssh -l administrator 10.10.10.2
```

- Log in with the local account password from the lab, enter privileged EXEC mode, and save the configuration.

**Concept learned:** `transport input ssh` restricts incoming VTY management connections to SSH. `login local` checks the local username database. SSH encrypts the management session; Telnet does not.

### Lab 4 – Build a Switch and Router Network (topology example)

The Module 11.4 tutored activity asks me to connect the devices, configure the PCs, configure the router, configure the switch, and verify end-to-end connectivity.

#### Topology screenshot

![Packet Tracer topology example: PCA connected to S1, then R1, then PCB.](../images/module-11-small-network-topology.webp)

*The screenshot shows PCA → S1 → R1 → PCB. At the time of this screenshot, the PCA–S1 link indicators were green, while the links around R1 were red. This was the initial troubleshooting state, not evidence that end-to-end connectivity was working.*

#### Troubleshooting note from my topology

Pings between PCA and PCB were unsuccessful. The red link indicators around R1 suggested that the router-facing connections were down. The next checks are:

1. On R1, run `show ip interface brief` to identify the connected interfaces and their status.
2. Enter interface configuration mode for each interface connected to S1 or PCB.
3. Use `no shutdown` on the correct interfaces.
4. Check the interfaces again and confirm that the links become active.
5. Verify the IP address, subnet mask, and default gateway on both PCs.
6. Retry the ping from PCA to PCB.

Example interface activation (use the actual interface names shown on R1):

```cisco
R1> enable
R1# configure terminal
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface gigabitEthernet 0/1
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ip interface brief
```

**Verification still to record:** The screenshot shows the initial red links. A later screenshot or ping result is needed before recording that both router links came up or that the PCA-to-PCB ping succeeded.

### Lab 5 – Troubleshoot Default Gateway Issues

**Objective:** Complete the network documentation, isolate local and remote connectivity problems, implement one solution at a time, and verify each fix.

#### Correct addressing table

| Device | Interface | IPv4 address | Subnet mask | Default gateway |
|---|---|---:|---:|---:|
| R1 | G0/0 | `192.168.10.1` | `255.255.255.0` | N/A |
| R1 | G0/1 | `192.168.11.1` | `255.255.255.0` | N/A |
| S1 | VLAN 1 | `192.168.10.2` | `255.255.255.0` | `192.168.10.1` |
| S2 | VLAN 1 | `192.168.11.2` | `255.255.255.0` | `192.168.11.1` |
| PC1 | NIC | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| PC2 | NIC | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| PC3 | NIC | `192.168.11.10` | `255.255.255.0` | `192.168.11.1` |
| PC4 | NIC | `192.168.11.11` | `255.255.255.0` | `192.168.11.1` |

#### Troubleshooting method

1. Verify the network documentation and addressing table.
2. Test devices on the same network first.
3. Use the test results to isolate where the problem is.
4. Check each device's IP address, subnet mask, and default gateway.
5. Choose one appropriate solution and implement it.
6. Repeat the test to verify the fix.
7. Test end-to-end connectivity between networks and document the results.

The activity's sample testing table identifies an unsuccessful PC1-to-PC2 ping and lists an incorrect IP address on PC1 as the issue. The suggested solution is to correct PC1's IP address to match the addressing table. The extracted activity text does not state the incorrect starting address, so it is not guessed here.

#### Useful checks and commands

On a Packet Tracer PC:

```text
ipconfig
ping 192.168.10.11
ping 192.168.10.1
ping 192.168.11.10
```

On a Cisco switch, check the SVI and configure its default gateway if it needs management from another network:

```cisco
show ip interface brief
configure terminal
ip default-gateway 192.168.10.1
end
show running-config
```

On R1, verify the router interfaces and routing information:

```cisco
show ip interface brief
show ip route
```

**Concept learned:** A correct default gateway is required when a host or switch needs to reach devices outside its local IP network. Troubleshooting should be systematic: test, isolate, fix one issue, and test again.

---

## Quick command reference

| Command | Use |
|---|---|
| `enable` | Enter privileged EXEC mode. |
| `configure terminal` | Enter global configuration mode. |
| `hostname R1` | Set a device hostname. |
| `enable secret password` | Protect privileged EXEC mode. |
| `line console 0` | Configure console access. |
| `line vty 0 4` / `line vty 0 15` | Configure remote-access lines. |
| `password password` | Set a line password. |
| `login` | Require the configured line password. |
| `login local` | Authenticate using the local username database. |
| `service password-encryption` | Obscure plaintext line passwords in the configuration. |
| `banner motd #message#` | Configure a login warning banner. |
| `interface vlan 1` | Configure the VLAN 1 SVI. |
| `ip address ADDRESS MASK` | Assign an interface IP address and mask. |
| `ip default-gateway ADDRESS` | Set a Layer 2 switch's default gateway. |
| `ip domain-name DOMAIN` | Set the domain name used for SSH key generation. |
| `crypto key generate rsa` | Generate RSA keys for SSH. |
| `username USER secret PASSWORD` | Create a local user account. |
| `transport input ssh` | Allow incoming SSH on VTY lines. |
| `ip ssh version 2` | Enable SSH version 2. |
| `no shutdown` | Administratively enable an interface. |
| `show ip interface brief` | Quickly inspect interface IPs and status. |
| `show ip ssh` | Check SSH configuration and version. |
| `show ssh` | Check SSH connections. |
| `show running-config` | Display the active configuration. |
| `show startup-config` | Display the saved configuration. |
| `copy running-config startup-config` | Save the current configuration. |
| `ping ADDRESS` | Test IP connectivity. |
| `show ip route` | Display the router's routing table. |

## Revision checklist

- [ ] Explain why a Layer 2 switch can forward frames without an IP address.
- [ ] Explain why a switch needs an SVI for remote management.
- [ ] Configure a VLAN 1 SVI with an IP address and subnet mask.
- [ ] Configure a hostname, console password, VTY access, and `enable secret`.
- [ ] Explain what `login` and `login local` do.
- [ ] Explain what `service password-encryption` does.
- [ ] Configure SSH using a domain name, RSA keys, a local user, and VTY settings.
- [ ] Explain why SSH is preferred over Telnet.
- [ ] Configure a router interface and enable it with `no shutdown`.
- [ ] Explain the difference between running and startup configurations.
- [ ] Explain when a host uses its default gateway.
- [ ] Configure a Layer 2 switch's default gateway with `ip default-gateway`.
- [ ] Use `show ip interface brief`, `show ip route`, `ipconfig`, and `ping` to troubleshoot connectivity.

## Module progress

- Module 11 quiz/exam: **Passed with 84%** (my reported result).
- Lab documentation: built from the supplied Cisco text extracts. Topology screenshot included as an example; additional screenshots or final ping results can be added as I complete or verify each lab.