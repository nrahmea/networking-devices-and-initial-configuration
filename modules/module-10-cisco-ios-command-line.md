# Module 10: The Cisco IOS Command Line

**Course:** Cisco Networking Academy – Networking Devices and Initial Configuration  
**Module:** 10 – The Cisco IOS Command Line  
**Module objective:** Use the Cisco IOS.

---

## 1. Introduction

Cisco networking devices such as routers and switches use an operating system called **Cisco IOS**.

The **Command Line Interface (CLI)** is a text-based program used to enter IOS commands. Network technicians use it to:

- Configure Cisco devices.
- Monitor device operation.
- View device information.
- Maintain and troubleshoot networks.

The CLI is similar on many Cisco routers and switches. Once you understand the basic commands and modes, you can use the same skills on different devices.

## 2. IOS Navigation

### 2.1 What is the CLI?

The Cisco IOS CLI allows a technician to enter commands and receive text output from a device.

A command can change the device configuration or display the current status of a process or function.

The CLI can be used for both:

- **In-band management:** Management traffic travels through the network.
- **Out-of-band management:** Management uses a separate connection, such as a console connection.

### 2.2 User EXEC mode

When you first access the CLI, you normally start in **User EXEC mode**.

The prompt ends with a greater-than sign:

~~~text
Switch>
Router>
~~~

User EXEC mode:

- Provides a limited set of basic monitoring commands.
- Is often called view-only mode.
- Does not allow commands that change the device configuration.

### 2.3 Privileged EXEC mode

To access more commands and features, enter the enable command:

~~~text
Switch> enable
Switch#
~~~

The prompt changes from **>** to **#**.

Privileged EXEC mode:

- Provides access to all commands and features described by the course.
- Allows monitoring and management commands.
- Allows access to higher configuration modes.

To leave privileged EXEC mode and return to User EXEC mode, use:

~~~text
Switch# disable
Switch>
~~~

### 2.4 Global configuration mode

From Privileged EXEC mode, enter:

~~~text
Switch# configure terminal
~~~

IOS may display:

~~~text
Configuring from terminal, memory, or network [terminal]?
~~~

Press Enter to accept the default terminal option.

The prompt changes to:

~~~text
Switch(config)#
~~~

**Global configuration mode** is used to make changes to the device configuration.

### 2.5 Interface configuration mode

Some configuration commands enter a more specific submode.

The course gives this example:

~~~text
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface gigabitethernet 0/0/0
R1(config-if)#
~~~

The prompt ending in **(config-if)#** means the device is in interface configuration mode.

The prompt helps you recognise which mode you are using.

### 2.6 Recognise the prompts

| Prompt ending | IOS mode |
|---|---|
| Switch&gt; | User EXEC |
| Switch# | Privileged EXEC |
| Switch(config)# | Global configuration |
| Switch(config-if)# | Interface configuration |

Remember:

- **>** means User EXEC.
- **#** means Privileged EXEC or a configuration mode.
- The text in parentheses identifies the configuration mode.

### 2.7 Moving between modes

Common commands:

| Command | Purpose |
|---|---|
| enable | Move from User EXEC to Privileged EXEC |
| configure terminal | Move from Privileged EXEC to Global configuration |
| exit | Move back one level or leave the current mode |
| end | Leave configuration mode and return to Privileged EXEC |
| Ctrl+Z | Leave configuration mode and return to Privileged EXEC |
| disable | Move from Privileged EXEC to User EXEC |

Example:

~~~text
Switch> enable
Switch# configure terminal
Switch(config)# exit
Switch#
~~~

In the Packet Tracer activity, the command **end**, **exit**, or **Ctrl+Z** can be used to return from global configuration mode to Privileged EXEC. The shortcut table in the course also explains that Ctrl+Z returns to Privileged EXEC from any configuration mode.

## 3. Help and Command Navigation

### 3.1 The question mark

IOS provides context-sensitive help.

Enter a question mark to see the commands available in the current mode:

~~~text
Switch> ?
~~~

The commands shown depend on the mode that you are in. Privileged EXEC mode offers more commands than User EXEC mode.

You can also type part of a command followed by a question mark.

Examples:

~~~text
Switch> t?
Switch> te?
~~~

The help output becomes more specific as you enter more characters.

In the Packet Tracer activity:

- T? lists commands beginning with T.
- Te? lists commands beginning with TE.

This is called **context-sensitive help**.

### 3.2 Tab completion

You can press Tab to complete a command, as long as the characters typed are enough to identify only one command.

Example:

~~~text
Switch> en<Tab>
Switch> enable
~~~

The Tab key completes the partial command.

However, if the characters are not unique, IOS cannot complete it.

The activity explains that Te is not enough because more than one command begins with those letters, such as telnet and terminal.

### 3.3 Abbreviating commands

Commands and keywords can be shortened to the minimum number of characters that identify a unique command.

Example from the course:

- configure can be shortened to conf.
- con is not enough because more than one command begins with con.

The same rule applies to keywords.

**Important:** A shortened command must still be unique in the current mode.

## 4. The IOS Command Structure

### 4.1 General command structure

An IOS command generally has this structure:

~~~text
Prompt + command + space + keyword(s) or argument(s)
~~~

Examples:

~~~text
Switch> show ip protocols
Switch> ping 192.168.10.5
~~~

A command is made up of:

- **Prompt:** Shows the device and current IOS mode.
- **Command:** The command you want IOS to run.
- **Keyword:** A specific parameter already defined by IOS.
- **Argument:** A value supplied by the user.

For example, in the command:

~~~text
Switch> ping 192.168.10.5
~~~

- Command: ping
- Argument: 192.168.10.5

In this command:

~~~text
Switch> show ip protocols
~~~

- Command: show
- Keywords: ip protocols

After entering the complete command, press Enter.

### 4.2 Understanding command syntax notation

Cisco uses formatting symbols to explain how a command must be entered.

| Notation | Meaning |
|---|---|
| **Boldface** | Enter the command or keyword exactly as shown |
| *Italic* | Supply your own value for this argument |
| [x] | Optional element |
| {x} | Required element |
| [x { y \| z }] | Optional group containing a required choice between y and z |

Example:

~~~text
ping ip-address
~~~

The command is ping. You must replace ip-address with the address you want to test.

For example:

~~~text
ping 10.10.10.5
~~~

Another example:

~~~text
traceroute ip-address
~~~

You provide the destination IP address, such as:

~~~text
traceroute 192.168.254.254
~~~

### 4.3 A more complex syntax example

The course gives this command syntax:

~~~text
switchport port-security aging { static | time time | type {absolute | inactivity}}
~~~

The braces show that a choice is required. The vertical line separates the available choices.

When you need more information about a particular IOS command, the **Cisco IOS Command Reference** is the definitive source for that command's syntax and description.

## 5. IOS Hotkeys and Shortcuts

The IOS CLI has keyboard shortcuts to make command entry and editing faster.

### 5.1 Editing the command line

| Keystroke | Action |
|---|---|
| Tab | Completes a partial command name |
| Backspace | Erases the character to the left of the cursor |
| Ctrl+D | Erases the character at the cursor |
| Ctrl+K | Erases from the cursor to the end of the command line |
| Esc, then D | Erases from the cursor to the end of the word |
| Ctrl+U or Ctrl+X | Erases from the cursor back to the beginning of the command line |
| Ctrl+W | Erases the word to the left of the cursor |
| Ctrl+A | Moves the cursor to the beginning of the line |
| Left Arrow or Ctrl+B | Moves the cursor one character left |
| Esc, then B | Moves the cursor one word left |
| Esc, then F | Moves the cursor one word right |
| Right Arrow or Ctrl+F | Moves the cursor one character right |
| Ctrl+E | Moves the cursor to the end of the command line |
| Up Arrow or Ctrl+P | Recalls the previous command in the history buffer |
| Down Arrow or Ctrl+N | Moves to the next command in the history buffer |
| Ctrl+R, Ctrl+I, or Ctrl+L | Redisplays the system prompt and command line after a console message |

**Note from the course:** The Delete key is not recognised by the IOS command line for deleting the character to the right of the cursor.

### 5.2 When output displays --More--

Sometimes command output is longer than the terminal window. IOS then displays:

~~~text
--More--
~~~

Use these keys:

| Keystroke | Action |
|---|---|
| Enter | Displays the next line |
| Space | Displays the next screen |
| Any other key | Ends the display and returns to the previous prompt |
| y | Acts like Space and answers yes to the prompt |

### 5.3 Exiting or interrupting an operation

| Keystroke | Action |
|---|---|
| Ctrl+C | In configuration mode, ends configuration mode and returns to Privileged EXEC; in setup mode, aborts back to the command prompt |
| Ctrl+Z | In configuration mode, ends configuration mode and returns to Privileged EXEC |
| Ctrl+Shift+6 | Break sequence used to abort DNS lookups, traceroutes, pings, and interrupt an IOS process |

## 6. The Navigate the IOS Packet Tracer Activity

The supplied Packet Tracer activity has three parts:

1. Establish basic connections, access the CLI, and explore help.
2. Explore EXEC modes.
3. Set the clock.

### 6.1 Connect to the switch and open the CLI

The activity uses a console connection between PC1 and switch S1.

1. Select the light-blue Console cable.
2. Connect one end to the PC's RS-232 port.
3. Connect the other end to the switch's Console port.
4. On PC1, open Desktop, then Terminal.
5. Check the terminal port settings.

The activity asks for the bits-per-second setting. The default shown is:

**9600 bits per second**

Press Enter when the terminal displays:

~~~text
Press RETURN to get started!
~~~

The prompt should appear as:

~~~text
S1>
~~~

### 6.2 Explore context-sensitive help

At the User EXEC prompt:

~~~text
S1> ?
~~~

The activity checks which commands are available.

It then uses:

~~~text
S1> t?
S1> te?
~~~

This demonstrates how IOS displays more specific help as more characters are entered.

### 6.3 Enter Privileged EXEC mode

The activity uses the enable command:

~~~text
S1> enable
S1#
~~~

The prompt changes from S1&gt; to S1#.

The activity shows that Privileged EXEC mode has more available commands. For example, five commands beginning with C are shown:

- clear
- clock
- configure
- connect
- copy

### 6.4 Enter Global configuration mode

From Privileged EXEC mode:

~~~text
S1# configure
~~~

IOS asks where to configure from:

~~~text
Configuring from terminal, memory, or network [terminal]?
~~~

Press Enter to accept the default.

The prompt becomes:

~~~text
S1(config)#
~~~

Return to Privileged EXEC mode with:

~~~text
S1(config)# exit
S1#
~~~

### 6.5 Use help to set the clock

The activity uses the clock command to practise command syntax and context-sensitive help.

Display the clock:

~~~text
S1# show clock
~~~

The example in the activity displays a time and date. The sample year is 1993.

Entering only clock produces:

~~~text
% Incomplete command
~~~

This means the command needs more parameters.

Ask IOS what comes next:

~~~text
S1# clock ?
~~~

The activity shows:

~~~text
set  Set the time and date
~~~

Then ask what information is needed after clock set:

~~~text
S1# clock set ?
~~~

IOS requests the current time in this format:

~~~text
hh:mm:ss
~~~

The activity then uses 24-hour time and asks for the day and month.

Example command from the activity:

~~~text
S1# clock set 15:00:00 31 Jan 2035
~~~

Check the result with:

~~~text
S1# show clock
~~~

### 6.6 Recognise common command errors

The activity demonstrates three different IOS messages.

| Example | IOS message | Meaning |
|---|---|---|
| Enter cl | % Ambiguous command: "cl" | More than one command starts with those characters |
| Enter clock without required parameters | % Incomplete command | More information is needed |
| Enter an invalid value, such as an invalid time or day | % Invalid input detected at '^' marker. | IOS identifies the location of invalid input |

The caret symbol (^) points to the part of the command where IOS detected the problem.

## 7. View Device Information with show Commands

### 7.1 What are show commands?

Cisco IOS **show commands** display information about a router or switch.

Network technicians use them to:

- View configuration files.
- Check interface status.
- Check for error messages.
- View routing and protocol information.
- Verify the operational status of a device.

### 7.2 Common show commands

| Command | What it verifies |
|---|---|
| show running-config | Current configuration and settings |
| show interfaces | Interface status and error messages |
| show ip interface | Layer 3 information of an interface |
| show arp | Known hosts on the local Ethernet LAN |
| show ip route | Layer 3 routing information |
| show protocols | Which protocols are operational |
| show version | Memory, interfaces, and device licenses |

### 7.3 show running-config

~~~text
R1# show running-config
~~~

Displays the current configuration and settings.

The course example includes configuration such as:

- IOS version.
- Hostname.
- Interface descriptions.
- Interface IP addresses and subnet masks.
- Routing protocol configuration.
- Login and line settings.
- Message-of-the-day banner.

Use this command when you need to inspect how the device is currently configured.

### 7.4 show interfaces

~~~text
R1# show interfaces
~~~

Displays interface status and error messages.

The course example includes information such as:

- Interface name.
- Whether the interface and line protocol are up or down.
- Hardware address.
- Interface IP address.
- MTU and bandwidth.
- Duplex and link type.
- Input and output rates.
- Packet counts and error counters.

This command is useful when checking whether an interface is working correctly.

### 7.5 show ip interface

~~~text
R1# show ip interface
~~~

Displays Layer 3 information about interfaces.

The course example includes:

- Interface status.
- IP address and subnet information.
- Broadcast address.
- MTU.
- Helper address.
- Access-list information.
- Proxy ARP status.
- Other IP-related settings.

### 7.6 show arp

~~~text
R1# show arp
~~~

Displays known IPv4 hosts on the local Ethernet LAN and their MAC address mappings.

The output includes columns such as:

- Protocol.
- Address.
- Age.
- Hardware address.
- Type.
- Interface.

This is the router's ARP information. It is not the same as the switch MAC address table.

### 7.7 show ip route

~~~text
R1# show ip route
~~~

Displays the Layer 3 routing information used by the router.

The routing table can show:

- Connected routes.
- Local routes.
- Static routes.
- Routes learned through routing protocols.
- The gateway of last resort, if configured.

The example output uses route codes such as:

| Code | Meaning shown in the example |
|---|---|
| L | Local |
| C | Connected |
| S | Static |
| R | RIP |
| B | BGP |
| O | OSPF |
| D | EIGRP |

The routing table helps a technician understand how the router knows where to forward packets.

### 7.8 show protocols

~~~text
R1# show protocols
~~~

Displays which protocols are operational.

The course example shows whether IP routing is enabled and whether interfaces and their line protocols are up or down.

### 7.9 show version

~~~text
R1# show version
~~~

Displays information about the device, including:

- IOS software version.
- Device uptime.
- System image.
- Last reload information.
- License information.
- Processor and memory information.
- Number and types of interfaces.
- Configuration register.

Use it to check the software and hardware information of a router or switch.

## 8. Packet Tracer — Use Cisco IOS Show Commands

The supplied activity is designed to give practice with Cisco IOS show commands.

Its purpose is to explore how show commands display information about device configuration and operation.

The course lists this as the practical activity for Module 10.3.

## 9. Quick Command Reference

### IOS navigation

| Task | Command |
|---|---|
| Enter Privileged EXEC | enable |
| Return to User EXEC | disable |
| Enter Global configuration | configure terminal |
| Leave a configuration mode | exit, end, or Ctrl+Z (depending on where you are) |
| Display help | ? |
| Complete a unique partial command | Tab |

### Device information

| Task | Command |
|---|---|
| View current configuration | show running-config |
| Check interfaces and errors | show interfaces |
| View interface Layer 3 information | show ip interface |
| View ARP information | show arp |
| View routing table | show ip route |
| Check operational protocols | show protocols |
| View software, hardware, memory, and licenses | show version |

### Command-line support

| Task | Command or key |
|---|---|
| Display help for a command | command ? |
| Display commands beginning with a letter | letter? |
| Complete a unique command | Tab |
| Recall previous command | Up Arrow or Ctrl+P |
| Recall next command | Down Arrow or Ctrl+N |
| Display the next output screen | Space at --More-- |
| Stop a ping, traceroute, or lookup | Ctrl+Shift+6 |

## 10. Module Summary

- The Cisco IOS CLI is a text-based interface used to configure, monitor, and maintain Cisco devices.
- User EXEC mode provides limited basic monitoring commands and uses the > prompt.
- Privileged EXEC mode provides access to all commands and features and uses the # prompt.
- Global configuration mode is entered with configure terminal.
- The prompt identifies the current IOS mode.
- The question mark (?) displays context-sensitive help.
- Tab completes a command when the partial command is unique.
- Commands can be abbreviated only when the abbreviation is unique.
- An IOS command contains a command and may contain keywords and arguments.
- Boldface, italics, square brackets, braces, and vertical bars have specific meanings in command syntax.
- Keyboard shortcuts make command entry and editing faster.
- The --More-- prompt appears when output is longer than the terminal window.
- show commands allow technicians to view device configuration and operational information.
- show running-config displays the current configuration.
- show interfaces displays interface status and errors.
- show ip interface displays Layer 3 interface information.
- show arp displays known IPv4-to-MAC mappings.
- show ip route displays routing information.
- show protocols displays operational protocol information.
- show version displays software, hardware, memory, interface, and license information.

---

## 11. Quick Revision Checklist

- [ ] Explain what the Cisco IOS CLI is used for.
- [ ] Recognise User EXEC mode from the > prompt.
- [ ] Recognise Privileged EXEC mode from the # prompt.
- [ ] Enter Privileged EXEC mode with enable.
- [ ] Enter Global configuration mode with configure terminal.
- [ ] Recognise the interface configuration prompt.
- [ ] Return to Privileged EXEC mode using the appropriate exit command or shortcut.
- [ ] Use ? to display context-sensitive help.
- [ ] Use Tab completion when a command is unique.
- [ ] Explain why an abbreviation such as con can be ambiguous.
- [ ] Identify commands, keywords, and arguments.
- [ ] Explain the command syntax symbols: boldface, italics, [ ], { }, and |.
- [ ] Recall the main IOS keyboard shortcuts.
- [ ] Explain how to navigate output at the --More-- prompt.
- [ ] Recognise the difference between incomplete, ambiguous, and invalid command messages.
- [ ] Identify the purpose of show running-config.
- [ ] Identify the purpose of show interfaces and show ip interface.
- [ ] Identify the purpose of show arp and show ip route.
- [ ] Identify the purpose of show protocols and show version.

---

## Source Material

These notes are based on the supplied Cisco Networking Academy Module 10 materials:

- 10.0 Introduction.
- 10.1 IOS Navigation.
- 10.2 The Command Structure.
- 10.3 View Device Information.
- Packet Tracer — Navigate the IOS.
- Packet Tracer — Use Cisco IOS Show Commands.

The supplied files did not include a separate extract for 10.4, The Cisco IOS Command Line Summary. The recap and revision checklist above are therefore compiled from the supplied 10.0–10.3 content.
