# Modbus BACnet Gateway: user guide

A gateway between Modbus and BACnet that runs on an ordinary computer. It has three sides, and you decide point by point what goes where between them:

- **Modbus devices**, over Modbus TCP or RS485 (RTU, ASCII, RTU over TCP).
- **This computer as a BACnet device.** The computer appears on the BACnet network as a device of its own, with its own objects.
- **Other BACnet devices** on the network.

What you can map:

- **Modbus → this computer.** Registers of Modbus devices appear as objects of this computer's BACnet device, for a building management system to read and command.
- **BACnet devices → this computer.** Objects of other BACnet devices appear as objects of this computer's device; commands are passed on to them.
- **Objects of their own.** Objects of this computer's device without a source, which BACnet clients read and write.
- **Modbus ↔ BACnet devices.** A register and an object of another BACnet device are linked directly: the source side is written to the other side whenever it changes.
- **BACnet → Modbus.** Objects of BACnet devices appear as registers of a Modbus server, for a PLC or SCADA system to read and write.

Around the mapping:

- **The Local BACnet device page** lists every object of this computer's BACnet device with its live value, status, alarms and COV subscribers. A new object gets the next free number of its type by itself (BO-1, BO-2 …).
- **Device instance, name and network settings**, including foreign device registration and **this computer as a BBMD** with its broadcast distribution table (BDT).
- **Object properties:** name, description, units, state texts, COV increment, polarity (invert) for binaries, and a bit mask for registers.
- **COV and alarms:** BACnet clients can subscribe to value changes; analog objects can have high and low limits, binary objects an alarm state, and every object a fault alarm, reported through notification classes (intrinsic reporting) and acknowledged from the BACnet side or on the Alarms tab.
- **Project file and backups:** download and open the whole configuration as one file, automatic daily backups, and Excel (`.xlsx`) or CSV lists of registers and BACnet points.
- **Status & diagnostics and a log page:** which devices are online, request and error counters, and a log of what happened, also kept in a file.
- **Trends:** the history of the objects of this computer as a chart, kept on disk, and as Trend Log objects that a building management system reads. See [Trends](#trends).
- **This computer as a BACnet device, or not:** a switch in Settings. Off, the gateway only reads and writes other BACnet devices and connects them with Modbus. See [This computer on BACnet: on or off](#this-computer-on-bacnet-on-or-off).
- **Users and sign-in:** user names and passwords with three roles (administrator, operator, viewer), and an audit log of who changed what. See [Users and sign-in](#users-and-sign-in).
- **Access by IP address and HTTPS:** a setting opens the user interface to other computers in the network, encrypted with HTTPS if you like. See [Access from other computers](#access-from-other-computers).
- **Windows installer, service and tray icon:** a setup program with shortcuts, a firewall rule and, if chosen, the Windows service, which runs the gateway from the start of Windows without anyone signed in. See [Windows: installer, service and tray icon](#windows-installer-service-and-tray-icon).
- **E-mail notifications** of alarms and of devices that stop answering. See [E-mail notifications](#e-mail-notifications).
- **Nine languages:** English, Turkish, German, Spanish, French, Russian, Italian, Portuguese (Brazil) and Arabic (right to left), with the program's own messages and e-mails. The interface opens in English; the first dialog, the globe button at the top right, or Settings → Language, switches it. See [Languages](#languages).
- **A guided tour and a Getting started page** for a first-time user: the pages in the order a gateway is set up, a checklist that marks what is done, tips for large installations and what to check when a value is wrong.
- **Large installations:** dozens of Modbus and BACnet devices with thousands of points stay readable and quick: search, filters and folding groups on every list, unit-ID and address clash checks, a Modbus unit ID per BACnet device, BACnet number blocks per device, and the load of every RS485 line. See [Many devices and points](#many-devices-and-points).

It is one executable file that runs without installation; for Windows there is an installer as well. The user interface opens in your web browser.

![Overview](docs/screenshots/overview.png)

## Quick start

1. Install it with `…_windows_amd64_setup.exe` and start it from the Start menu, or simply double-click the `.exe`, which runs without installation. Your browser opens `http://127.0.0.1:8503`. On the first visit it shows the license agreement, which you accept once in each browser, and then offers a two-minute tour of the pages; the **Guide** button at the top right starts it again and opens **Getting started**.
2. No hardware at hand? Press **Try the demo**. It starts the two built-in demo devices, adds a simulated Modbus device and a simulated BACnet device, maps their points in both directions and starts the gateway. The demo devices run only once you ask for the demo; they answer on this computer only.
3. Open **Mapping** and watch the values pass, and **Local BACnet device** for the objects this computer offers on BACnet.

Keep the program's window open while the gateway is in use. *Settings → Start the gateway when the program starts* makes a computer resume by itself after a restart.

When the gateway first opens its BACnet port, Windows asks whether the program may communicate on your networks. Allow it for the network your BACnet devices are on; without it, other computers cannot reach the gateway. The demo works either way, because it stays inside this computer.

## Modbus → BACnet

![Modbus to BACnet](docs/screenshots/mapping-to-bacnet.png)

1. **Modbus devices** — add the device: Modbus TCP, Modbus RTU on an RS485 adapter, RTU over TCP, or Modbus ASCII.
2. **Modbus registers** — list the values to read: address, data type, byte order, scale, unit. A CSV list can be imported, and *Tools* can scan a device whose addresses you do not know.
3. **Mapping → Modbus → BACnet** — press **Publish all registers**, or publish them one by one.

Each register becomes one object of the gateway's BACnet device:

| Modbus register | BACnet object | From BACnet |
|---|---|---|
| Input register, number | Analog Input (AI) | read |
| Holding register, number | Analog Value (AV), or Analog Output | read and command |
| Discrete input, or one bit of an input register | Binary Input (BI) | read |
| Coil, or one bit of a holding register | Binary Value (BV), or Binary Output | read and command |
| Text | — | not published |

Type, instance number, object name and unit of every object can be changed. The unit is taken from the register's unit (`°C`, `kWh`, `bar` …) where BACnet knows it.

**Scaling and conversion.** A register has a scale and an offset (value = raw × scale + offset), a data type and byte order, and for 16- and 32-bit registers a **bit mask**: with mask `0x0F00` only those bits are taken and shifted down, so one register can carry several small values. One bit of a register becomes an on/off value. Binary objects can be **inverted**: the register's 1 is then inactive on BACnet, and a command is written inverted to the register.

**Commands.** A writable object has the usual 16 priority levels. While nothing is commanded, its present value is the value in the Modbus device. When the BACnet side commands a value, the gateway writes it to the register and keeps it there: if the device changes the register by itself, the gateway writes the commanded value again. When the command is relinquished, the gateway stops enforcing; the register keeps its last value, because Modbus has no way to "release" it.

**Faults.** If a register cannot be read, or a command cannot be written, the object reports a fault in its status flags, and the Mapping page says why.

## Other BACnet devices on this computer's BACnet device

*Mapping → This computer on BACnet → Add object → Objects of …* (or *Publish on this computer* on a BACnet device's card) lists the objects of a BACnet device. Each object you tick becomes an object of this computer's device, of the same type, with the source's value.

A commandable object (AO, AV, BO, BV, MSO, MSV) stays commandable: a command written to this computer's object is passed on to the source object **at the same priority**, and released there when it is released here. Only the command in force is passed on; if it moves to another priority, the old priority is released at the source. Untick *Let BACnet clients command…* to publish such objects as inputs, read only. An object that cannot be read shows a fault in its status flags.

## Objects of their own

*Mapping → This computer on BACnet → Add object → An object of its own* makes an object without a source: any of the nine analog, binary and multi-state types, with a starting value (and state texts for multi-state objects). BACnet clients read it and, for commandable types, write it with the usual 16 priorities. What is written is kept while the program runs; after a restart the object starts at its starting value again.

## The Local BACnet device page

![Local BACnet device](docs/screenshots/local-device.png)

The page shows this computer as a BACnet device: every object with its present value, status flags, alarm state and COV subscribers, refreshed every second and a half. **Add object** offers the three kinds of objects above; **Point list** downloads the objects as an Excel workbook or a CSV file for the building management system.

**Numbers are given by themselves.** Choose the object type and leave the instance number empty: the object gets the next free number of its type, so binary outputs become BO-1, BO-2, BO-3 and so on. A number can still be typed in, and every object can be renumbered later.

**Object properties.** Editing an object opens *More properties*: description, the texts of the active and inactive states of binary objects, the COV increment of analog objects, and *Invert* for binary objects that come from a Modbus register (the register's 1 is shown as inactive; BACnet sees it as the Polarity property). The unit of an analog object is taken from the register's unit or chosen from the BACnet units.

**Tabs:**

- **Objects** — the list above.
- **Alarms** — active alarms with *Acknowledge* and *Acknowledge all*, the latest alarm transitions, and the notification classes.
- **COV subscriptions** — which BACnet clients subscribed to which objects, and for how much longer.
- **Device & network** — device instance, name, description and location, and the network (see [The two sides of the gateway](#the-two-sides-of-the-gateway)).

### Alarms

![Alarms](docs/screenshots/alarms.png)

An object can report alarms the BACnet way (intrinsic reporting):

| Object | Alarm |
|---|---|
| Analog | high limit and low limit, with a deadband |
| Binary | an alarm state (active or inactive) |
| Every object with a source | fault, when the source has not given a value for 10 seconds (communication lost) |

A delay says how long the condition must last. Alarms go to the recipients of a **notification class** (NC-1 "Alarms" is there from the start), which sets the priorities and which transitions must be acknowledged. A building management system finds the alarms through GetEventInformation and GetAlarmSummary, acknowledges them with AcknowledgeAlarm, and may add itself to a notification class's recipient list from the network (AddListElement); such a change is saved in the configuration. Every transition is also written to the log.

### COV

BACnet clients can subscribe to any object (SubscribeCOV and SubscribeCOVProperty, confirmed or unconfirmed, with a lifetime or without). Analog objects notify when the value changes by at least their COV increment (0: every change); binary and multi-state objects on every change of state; all objects when their status flags change.

## Links between Modbus devices and BACnet devices

*Mapping → Modbus ⇄ BACnet devices → Add link* connects a register of a Modbus device directly with an object of another BACnet device, without this computer's device in between. Choose the direction:

- **Modbus → BACnet:** whenever the register's value changes, it is written to the object's present value at the priority you choose (16 by default). The object must be commandable.
- **BACnet → Modbus:** whenever the object's value changes, it is written to the register. The register must be writable (holding register or coil); if the Modbus device changes it by itself, the gateway writes the object's value again.

On/off registers link with binary objects, numbers with analog or multi-state objects (the state number).

## BACnet → Modbus

![BACnet to Modbus](docs/screenshots/mapping-to-modbus.png)

1. **BACnet → BACnet devices to read** — press **Find devices**. The search asks the network (Who-Is); a device in another IP network is asked directly by its address.
2. **Choose objects** — the gateway reads the device's object list. Tick the objects you need.
3. **Mapping → BACnet → Modbus** — every object now has a register. Change the address, data type or scaling where your PLC needs something else.

![Choose objects](docs/screenshots/choose-objects.png)

| BACnet object | Modbus register (suggested) |
|---|---|
| Analog Input | input register, 32-bit float (2 registers) |
| Analog Value, Analog Output | holding register, 32-bit float |
| Binary Input | discrete input |
| Binary Value, Binary Output | coil |
| Multi-state Input | input register, 16-bit: the state number |
| Multi-state Value, Output | holding register, 16-bit: the state number |

Addresses are assigned in order from 0 and are protocol addresses (holding register 0 is the reference number 40001). A BACnet device can have a Modbus unit ID of its own (*Advanced settings → Modbus unit ID for its values*): its registers then start at address 0 under that unit ID, apart from the other devices. **Register list** on the Mapping page exports every register of the Modbus server, unit by unit, as Excel or CSV for the PLC programmer.

**Writing is off unless you allow it**, per object. Then what a Modbus master writes to the register is sent to the BACnet object at the BACnet priority you choose (16, the lowest, by default). The master gets its answer only after the BACnet device has answered.

**What a Modbus master sees when something is wrong:**

| Situation | Modbus exception |
|---|---|
| Address that is not mapped, or a write to a point that is read-only | 02 illegal data address |
| Half of a 32-bit value written, or a value the object cannot take | 03 illegal data value |
| The BACnet device refuses the write | 04 server device failure |
| The value of the object is not known (device not answering) | 0B gateway target device failed to respond |

A value that does not fit the register's data type is answered with 0B as well, never wrapped around.

## The two sides of the gateway

**BACnet** (*Local BACnet device → Device & network*). BACnet/IP on the network adapter and UDP port you choose (47808 by default), or BACnet MS/TP on an RS485 adapter. The gateway is one BACnet device; its instance number (847000 by default) and name must be unique in the BACnet network, so set them for your site. Changes apply at once, also while the gateway runs.

![Device and network](docs/screenshots/device-network.png)

For BACnet devices in other IP subnets there are three choices:

- **This subnet only** — broadcasts stay in the local network.
- **Foreign device** — the computer registers with the BBMD of another subnet (address and registration time) and renews the registration by itself. The page shows whether the BBMD accepted it.
- **This computer is the BBMD** — the computer passes broadcasts between its subnet and the BBMDs in its **broadcast distribution table** (BDT). Enter the other BBMDs with their port; "to the BBMD" (two-hop) works everywhere, a directed broadcast (one-hop, with the subnet mask) needs routers that pass it. This computer's own entry is added by itself. With *Accept foreign devices*, tools and devices in other subnets or behind a VPN can register with it; the page lists them (FDT). Read-BDT and Read-FDT are answered; Write-BDT from the network is refused, because the table is set here.

Only one program on a computer can use a UDP port for BACnet. If another BACnet program holds the port, the gateway says so and does not share the port silently; close the other program or choose another port.

**Modbus server** (*Mapping → BACnet → Modbus → Modbus server settings*). Modbus TCP on port 502 by default, with unit ID 1.

## Project file, backups and lists

*Settings → Project file* names the project and downloads the whole configuration as one file; **Open project file…** loads one (the configuration it replaces is backed up first). The program keeps backups in the `backups` folder next to the configuration: one a day when something changed, one before every import or restore, and any made with **Back up now**. The newest 30 are kept; each can be downloaded or restored from the Settings page.

Register lists are imported from CSV or Excel (`.xlsx`) files and exported as either (*Modbus registers*). The BACnet point list of this computer is exported from the Local BACnet device page.

## Status, diagnostics and log

**Status & diagnostics** shows the state of the gateway at a glance (devices online, objects, alarms, requests to the Modbus server) and, per device, whether it is online, when it last answered, and how many requests failed. **Reset counters** starts counting again.

**Log** lists what happened: start and stop, devices that go offline and come back, alarms and acknowledgements, configuration errors. It can be filtered, paused and downloaded. The same is written to `logs/gateway.log` next to the configuration; the file is renamed to `gateway.1.log` at 5 MB and four old files are kept.

## Many devices and points

The gateway is meant for installations with dozens of Modbus and BACnet devices and thousands of points:

- **Lists.** The device pages switch to a table when there are more than six devices; Modbus devices are grouped by connection (RS485 line or TCP gateway) with how busy it is. Every list has a search that matches any words of a name in any order, a filter for what needs attention, and groups that fold. Long lists show 250 rows first. The register page lists the devices at the side, with a search, once there are more than five.
- **Unit IDs.** Two enabled devices with one unit ID on one connection are refused, and the device dialog lists the unit IDs that are taken on its connection. **Duplicate** gives the copy the next free one.
- **Serial ports.** A COM port serves one purpose: Modbus devices, the Modbus server or BACnet MS/TP. Devices on one port must use the same line settings.
- **Shared connections.** Devices on one RS485 line or behind one TCP gateway take turns cycle by cycle, so a device that answers is not slowed down by every device that does not. Devices that do not answer are asked less often, up to every 10 seconds.
- **BACnet numbers.** A device can have a block of its own for the numbers of its objects on this computer (*Advanced settings → Own block*: 1000, 2000 …), so that its objects stay together.
- **Configuration check.** The Overview and Status & diagnostics pages list clashes: one unit ID twice on one connection, one serial port for two purposes or with two line settings, two BACnet devices at one address, devices without registers, and connections that are busier than the read intervals allow (with the devices that do not answer). *Status & diagnostics → Connections* shows how busy each connection is.
- **Speed.** The browser receives only values that changed and draws them at most once per frame. With 24 Modbus devices of 150 registers each, 12 BACnet devices and 4 200 mapped points, every page opens in well under a second.

## Access from other computers

*Settings → Web access → Open the user interface from other computers* opens the user interface to the network: other computers open it at `http://<this computer's IP>:8503`, and the page lists the addresses. The port can be changed there as well. Both apply at once. Off (the default), only a browser on this computer opens it. The `-listen` option of the command line, when given, takes the place of the setting.

Other computers get in only once there is a user (see below): until then the program answers this computer alone, whatever the setting says. Windows may ask once whether the program may accept connections; the installer adds a firewall rule instead.

**HTTPS.** *Encrypted connection (HTTPS) for other computers* in the same card serves HTTPS on the same port: other computers are sent to `https://<IP>:8503`, while this computer can keep using `http://localhost:8503`. The program makes a certificate for this computer's names and addresses (valid 825 days), shows its SHA-256 fingerprint and offers it for download. Browsers warn about it once because no known authority signed it: compare the fingerprint and accept it, or install the certificate on the other computers. **Use your own certificate…** takes a certificate and key (PEM) of your IT department instead; **Make a new certificate** helps after the computer got a new name or address.

## Users and sign-in

*Settings → Users → Add administrator* adds the first user. From then on everyone signs in, on this computer too. There are three roles:

| Role | May |
|---|---|
| Administrator | everything, including users and settings |
| Operator | look at everything, write values, acknowledge alarms, start and stop the gateway |
| Viewer | only look |

Passwords have at least 8 characters and are stored as PBKDF2-SHA256 hashes in `users.json` in the configuration folder, never in the project file. A session ends after 12 hours without use, and after 30 days in any case; changing a password or removing a user signs them out everywhere. After five wrong passwords from one address, sign-in waits 30 seconds, then twice as long after each further failure, up to 15 minutes.

**Forgotten password.** On the gateway computer, as the user who installed it, run `modbus-bacnet-gateway -set-password NAME` (with `-data FOLDER` if the configuration is kept elsewhere). It asks for the new password twice and creates the user as an administrator if there is none of that name.

**Audit log.** *Log → Changes* lists who did what and when, from which address: sign-ins and failed attempts, users, devices, registers, mappings, objects, settings, trends, values written by hand, alarms acknowledged, starting and stopping, imports and restores. It is kept in `logs/audit.jsonl`; at 4 MB the file is renamed to `audit.1.jsonl` and a new one begun.

The sign-in protects the user interface. BACnet and Modbus themselves have no passwords: anyone in the network can read and command the gateway's BACnet objects and Modbus server, as with any BACnet or Modbus device. Keep those in a network of their own.

## Trends

**Trends → Add trends…** records objects of this computer's BACnet device. Each trend is also a **Trend Log object** (TL-1, TL-2 …) of that device, which a building management system reads with ReadRange; it may also switch it on and off, and change its interval.

- **When to record:** at fixed times (10 seconds to an hour, or any interval up to a day), aligned to the clock, so every 15 minutes means at :00, :15, :30 and :45; or when the value changes (for analog objects by at least an increment).
- **Buffer:** 10 080 records by default (a week of minutes), up to 100 000; when it is full the oldest records give way, or recording stops, as chosen.
- The **chart** shows up to eight trends over the last hour, 8 hours, 24 hours, 7 days, 30 days or everything, with the values under the pointer. **Export CSV** downloads the records of the chart.
- Records are saved in the `trends` folder of the configuration every 10 seconds and are kept across restarts. Trends record while the gateway runs and this computer is a BACnet device.

## This computer on BACnet: on or off

*Settings → General → This computer is a BACnet device* is on by default. Switched off, the computer no longer appears on the BACnet network as a device of its own: it does not answer Who-Is, its objects, alarms and trend logs are paused, and Modbus registers are not published. The gateway still reads and writes other BACnet devices, links them with Modbus devices, and offers their objects to a PLC through the Modbus server. The objects of the Local BACnet device page stay in the configuration and come back when the switch is turned on.

**Coming back by itself.** A gateway is left alone for months, so it does not wait for anyone after a failure that passes:

- a Modbus device that stops answering is asked again with every cycle, and its connection or serial port is opened anew;
- the BACnet link is opened again every few seconds when it could not be opened (at the start of the computer the network adapter often has no address yet), when the address of its adapter went away, and when the serial adapter of an MS/TP line was pulled out;
- the Modbus server starts listening again when its TCP port was taken at the start, and opens its serial port again after the adapter was pulled out and put back;
- e-mails that could not be sent are kept and sent later (after 1 minute, then at growing intervals up to 30 minutes, for a day).

What the gateway is waiting for is shown on the Overview and written to the log once, not with every attempt.

**If the program ever ends unexpectedly**, the reason is kept in `logs/crash.log`; the next start moves it to `logs/crash-previous.log` and says so in the log. Send that file along when you report a problem.

## Windows: installer, service and tray icon

**Installer.** `modbus-bacnet-gateway_<version>_windows_amd64_setup.exe` asks for an administrator's approval and installs the program into *Program Files*, in the language of your choice (the nine of the program). Its parts:

- the program, its README and the licenses (always);
- shortcuts in the Start menu and on the desktop, for all users;
- a **Windows Firewall rule** that lets BACnet clients, Modbus masters and other computers reach the gateway (a rule for the installed program; rules that Windows made for a copy of the program somewhere else stay as they are);
- the **Windows service** (not chosen by default).

Running a newer installer updates the program: it stops the service, asks you to close a running program, and keeps the configuration. *Windows Settings → Apps* removes it, with the service and the firewall rule; the configuration, logs, trends and backups stay in `%AppData%\ModbusBACnetGateway`. The `.exe` alone still works without installation.

**Smart App Control.** The setup program is not code-signed yet. A Windows 11 computer with Smart App Control switched on refuses to run it (*An Application Control policy has blocked this file*). That is Windows' decision about the file, and no reason to switch Smart App Control off: Windows does not let it be switched on again without a reset. Windows judges the single-file program the same way, file by file; if it lets the program run, you can use the `.exe` without installation. Only a code-signing certificate for the program and its setup settles this for every computer.

**Windows service.** The service runs the gateway from the start of Windows, without anyone signed in, and always starts the gateway. It runs as the LocalSystem account with the configuration of the user who installed it, and Windows restarts it if it fails. Install it with the installer, with *Settings → Windows service → Install as Windows service…* (Windows asks for an administrator's approval; the program window then closes and the service takes over), or with `modbus-bacnet-gateway -install-service` as administrator. Its user interface is at `http://localhost:8503`. If a copy of the program that somebody started by hand holds that address, the service does not start a second gateway: Windows tries it again every few minutes, and it takes over once that copy is closed (`logs/service-errors.log` says what it is waiting for). *Remove service* on the same card, `-uninstall-service`, or uninstalling removes it again.

**Tray icon.** While the program runs as a window, its icon in the notification area shows whether the gateway runs, and its menu opens the user interface, starts and stops the gateway, and exits the program. Windows 11 puts a new icon behind the arrow (**^**) next to the clock: drag it from there onto the taskbar to keep it in view. `-no-tray` leaves it out.

## E-mail notifications

*Settings → E-mail notifications* sends an e-mail when an object goes into alarm or fault, when an alarm is over, and when a Modbus or BACnet device stops answering for a time you choose (and when it answers again). It needs a mail server (SMTP) with STARTTLS (port 587), TLS (port 465) or, inside a trusted network, none; a user name and password if the server asks for them; a sender; and the recipients. Messages that arrive within a few seconds go out together in one e-mail, in the language chosen there. **Send test e-mail** checks the settings. An e-mail that cannot be sent (mail server or network down) is kept and sent later. The mail settings, with the password, are kept in `mail.json` in the configuration folder, not in the project file or its backups.

## Limits

- Values written to objects of their own are not saved: after a restart those objects start at their starting value.
- Links write on change (and again after a failed write); they do not read back the BACnet object's priority array.
- The gateway's BACnet device answers Who-Is, ReadProperty, ReadPropertyMultiple, WriteProperty, ReadRange (trend logs), SubscribeCOV, SubscribeCOVProperty, GetEventInformation, GetAlarmSummary, AcknowledgeAlarm, and AddListElement and RemoveListElement on recipient lists. It has no segmentation, and no event log, schedule or calendar objects.
- Alarm events are kept in memory: after a restart the alarm history starts empty and every object starts in the normal state.
- Modbus → BACnet publishes numbers and on/off values. Multi-state objects cannot be created from registers, and text is not published.
- BACnet analog values are 32-bit floating point. A large counter (for example an energy meter above 16 777 216) loses its last digits on the BACnet side.
- BACnet → Modbus maps the present value of analog, binary and multi-state objects. Other object types and other properties are not offered.
- The gateway reads BACnet devices by polling (every 2 seconds by default, per device).
- Sign-in protects the user interface only; BACnet and Modbus have no passwords of their own.
- The published program and its installer are for 64-bit Windows 10 and 11 on Intel and AMD processors (x64).

## Command line

```
modbus-bacnet-gateway [options]

  -listen address               address the user interface is served on; when given, it takes the place of
                                Settings → Web access (default: from the settings, 127.0.0.1:8503)
  -data folder                  folder for the configuration
  -no-browser                   do not open the web browser on start
  -simulator-port port          TCP port of the built-in Modbus demo device, 0 switches it off (default 15020)
  -start-simulator              start the Modbus demo device with the program, not only when the demo is asked for
  -bacnet-simulator-port port   UDP port of the built-in BACnet demo device, 0 switches it off (default 47820)
  -start-bacnet-simulator       start the BACnet demo device with the program, not only when the demo is asked for
  -set-password name            set the password of a user (creating it as administrator if needed) and exit
  -install-service              Windows: install and start the Windows service (as administrator), then exit
  -uninstall-service            Windows: stop and remove the Windows service (as administrator), then exit
  -no-tray                      Windows: no icon in the notification area
  -version                      print the version and exit
```

Starting the program a second time opens the running one in the browser instead.

**Where the data is.** The configuration (`project.json`), the users (`users.json`), the mail settings (`mail.json`), the HTTPS certificate, and the `backups`, `logs` and `trends` folders are kept in `%AppData%\ModbusBACnetGateway`; the Windows service uses the configuration of the user who installed it.

**Access from other computers.** Turn it on in *Settings → Web access*, or start the program with `-listen 0.0.0.0:8503`, which takes the place of the setting. Other computers get in once there is a user.

## Languages

The interface is in English, Turkish (Türkçe), German (Deutsch), Spanish (Español), French (Français), Russian (Русский), Italian (Italiano), Portuguese of Brazil (Português) and Arabic (العربية). It opens in English. The first dialog, the globe button at the top right, **Settings → Language** and the sign-in page switch it; the choice is kept per browser. Arabic is written from right to left: the whole page mirrors.

The program's own messages are translated as well: field errors when a value is refused, the findings of the configuration check, connection errors of devices, the log, the e-mails (in the language chosen in the e-mail settings) and the menu of the tray icon (in the language of Windows). The log file stays in English.

Technical terms stay as the standards and the trade use them: BACnet object types (Analog Input, Binary Value …), Modbus tables (holding register, input register, coil, discrete input), Unit ID, device instance, BBMD, BDT, COV and foreign device. Numbers keep a decimal point in every language, as they do in the configuration.

## License, privacy and trademarks

Modbus BACnet Gateway is free to use under its license agreement (`LICENSE.txt`), which the program shows on the first start and under **Settings → About**. It is provided as is, without warranty; please read the agreement. Before you connect equipment in operation, try every new setting on a test setup, and do not use the program for life-safety or other critical functions.

- **Privacy** (`PRIVACY.txt`): the program sends no data to the publisher or anyone else, has no telemetry and does not check for updates. Everything it stores stays on the computer it runs on.
- **Open-source components** (`THIRD-PARTY-NOTICES.txt`): the licenses of the components the program and its installer contain.
- **Trademarks:** Modbus is a registered trademark of Schneider Electric USA, Inc. BACnet is a registered trademark of ASHRAE. Windows is a trademark of the Microsoft group of companies. Modbus BACnet Gateway is not affiliated with, endorsed or certified by them, by BACnet International (BTL) or by the Modbus Organization.
- **Contact:** MS, ms.nova61@icloud.com. Please report security problems to this address too.

© 2026 MS. All rights reserved.

---

## Türkçe hızlı başlangıç

Modbus BACnet Gateway, Modbus ile BACnet arasında çalışan bir dönüştürücüdür (gateway). Hangi noktanın nereye gideceğini tek tek siz seçersiniz. Arayüz web tarayıcınızda açılır; Türkçe, İngilizce, Almanca, İspanyolca, Fransızca, Rusça, İtalyanca, Portekizce (Brezilya) ve Arapça (sağdan sola) vardır. Arayüz İngilizce açılır; dili ilk açılıştaki pencereden, sağ üstteki küre düğmesiyle, **Ayarlar → Dil** ile ya da giriş sayfasından değiştirebilirsiniz. Programın kendi mesajları (hata metinleri, yapılandırma kontrolü, bağlantı hataları, log sayfası, e-postalar, tepsi menüsü) da çevrilidir; yalnızca log dosyası İngilizce kalır.

1. **Kurulum:** `…_windows_amd64_setup.exe` ile kurun ve Başlat menüsünden açın. İsterseniz `.exe` dosyası kurulumsuz da çalışır (çift tıklayın). Tarayıcıda `http://127.0.0.1:8503` açılır. İlk açılışta lisans sözleşmesi gösterilir; her tarayıcıda bir kez kabul edilir.
2. Donanım olmadan denemek için **Demoyu dene** düğmesine basın: yerleşik demo cihazları başlar, simüle bir Modbus cihazı ile simüle bir BACnet cihazı eklenir, noktaları eşlenir ve gateway başlar. Demo cihazları yalnızca demo istendiğinde çalışır.
3. **Eşleme** sayfasında değerlerin geçtiğini, **Yerel BACnet cihazı** sayfasında bilgisayarın BACnet nesnelerini izleyin.

**Üç taraf:** Modbus cihazları (TCP/IP veya RS485), bu bilgisayarın kendi BACnet cihazı (bilgisayar ağda kendi nesneleriyle bir BACnet cihazı gibi görünür) ve ağdaki diğer BACnet cihazları. *Eşleme* sayfasının üç sekmesi vardır:

- **BACnet'te bu bilgisayar:** bilgisayarın BACnet nesneleri. Her nesnenin değeri bir Modbus register'ından, başka bir BACnet cihazının nesnesinden gelir ya da kaynaksızdır (BACnet istemcilerinin yazdığı değeri tutar). Başka cihazdan gelen komut verilebilir nesnelere yazılan komut, kaynak nesneye aynı öncelikle iletilir.
- **BACnet › Modbus sunucusu:** BACnet nesneleri, bilgisayarın Modbus sunucusunda register olarak sunulur.
- **Modbus ⇄ BACnet cihazları:** bir Modbus register'ı ile başka bir BACnet cihazının nesnesi doğrudan bağlanır; seçilen yönde kaynak değiştikçe diğer tarafa yazılır.

**Yerel BACnet cihazı sayfası:** nesneler (canlı değer, durum, alarm, COV; numara boş bırakılırsa tipin sıradaki boş numarası: BO-1, BO-2 …), alarmlar (yüksek/düşük limit, alarm durumu, arıza; bildirim sınıfları, onaylama), COV abonelikleri ve cihaz/ağ ayarları (device instance, BACnet/IP veya MS/TP, foreign device, bu bilgisayar BBMD). Ölçekleme (çarpan, ofset, veri tipi, bayt sırası, bit maskesi) ve binary nesnelerde ters çevirme vardır.

**Bilgisayar BACnet cihazı olsun mu?** *Ayarlar → Genel → Bu bilgisayar bir BACnet cihazıdır* anahtarı kapatılırsa bilgisayar ağda kendi BACnet cihazı olarak görünmez (Who-Is'e cevap vermez, nesneleri, alarmları ve trendleri durur). Gateway yine diğer BACnet cihazlarını okur ve yazar, onları Modbus cihazlarıyla bağlar ve Modbus sunucusu üzerinden bir PLC'ye sunar. Nesneler yapılandırmada kalır; anahtar açılınca geri gelir.

**Trendler:** *Trendler → Trend ekle…* bu bilgisayarın BACnet nesnelerinin geçmişini kaydeder. Her trend aynı zamanda bilgisayarın BACnet cihazında bir **Trend Log** nesnesidir (TL-1, TL-2 …); bina otomasyon sistemi kayıtları ReadRange ile okur. Kayıt sabit aralıklarla (10 saniye – 1 saat ya da bir güne kadar istenen aralık, saate hizalı) ya da değer değiştikçe alınır. Tampon varsayılan 10 080 kayıttır (bir haftalık dakika), en fazla 100 000. Grafik son 1 saat … 30 gün veya tümünü gösterir, en fazla sekiz trend birlikte; **CSV olarak dışa aktar** kayıtları indirir. Kayıtlar diskte `trends` klasöründe saklanır, yeniden başlatmada kaybolmaz.

**Kullanıcılar ve giriş:** *Ayarlar → Kullanıcılar → Yönetici ekle* ilk kullanıcıyı ekler; bundan sonra herkes kullanıcı adı ve şifreyle girer (bu bilgisayarda da). Roller: **Yönetici** (her şey, kullanıcılar ve ayarlar dahil), **Operatör** (her şeyi görür, değer yazar, alarm onaylar, gateway'i başlatır/durdurur), **İzleyici** (yalnızca bakar). Şifre en az 8 karakterdir ve `users.json` dosyasında PBKDF2-SHA256 özeti olarak saklanır. Oturum 12 saat kullanılmazsa, en geç 30 günde biter. Bir adresten 5 yanlış denemeden sonra giriş 30 saniye bekletilir, her yeni hatada süre ikiye katlanır (en fazla 15 dakika). **Şifre unutulursa:** gateway bilgisayarında `modbus-bacnet-gateway -set-password KULLANICI` çalıştırın; yeni şifreyi iki kez sorar.

**Denetim günlüğü:** *Günlük → Değişiklikler* kimin neyi ne zaman değiştirdiğini gösterir: girişler ve başarısız denemeler, kullanıcılar, cihazlar, register'lar, eşlemeler, ayarlar, trendler, elle yazılan değerler, alarm onayları, başlatma/durdurma, içe aktarma ve geri yükleme. Dosya: `logs/audit.jsonl`.

**Diğer bilgisayarlardan erişim ve HTTPS:** *Ayarlar → Web erişimi → Kullanıcı arayüzünü diğer bilgisayarlardan aç* ile ağdaki bilgisayarlar arayüzü `http://<bu bilgisayarın IP'si>:8503` adresinden açar; ancak en az bir kullanıcı eklendikten sonra. Aynı kartta **HTTPS** açılınca diğer bilgisayarlar `https://` adresine yönlendirilir (aynı port); bu bilgisayar `http://localhost:8503` kullanmaya devam edebilir. Program bu bilgisayar için kendi sertifikasını üretir; tarayıcı ilk seferde uyarır: parmak izini karşılaştırıp kabul edin ya da sertifikayı indirip diğer bilgisayarlara kurun. BT biriminizin sertifikası da yüklenebilir. Not: giriş yalnızca arayüzü korur; BACnet ve Modbus protokollerinde şifre yoktur, bunları ayrı bir ağda tutun.

**Kurulum paketi, Windows hizmeti (servis), tepsi simgesi:** kurulum programı yönetici onayı ister ve programı *Program Files* altına kurar; seçenekler: Başlat menüsü ve masaüstü kısayolu, **Windows Güvenlik Duvarı kuralı**, **Windows hizmeti** (varsayılan kapalı). Yeni sürümün kurulumu programı günceller, yapılandırmayı korur. Kaldırma *Windows Ayarları → Uygulamalar* üzerinden yapılır; yapılandırma, loglar, trendler ve yedekler `%AppData%\ModbusBACnetGateway` klasöründe kalır. **Hizmet**, gateway'i Windows açılırken, kimse oturum açmamışken de, kuran kullanıcının yapılandırmasıyla başlatır ve hata olursa yeniden başlatır; *Ayarlar → Windows hizmeti → Windows hizmeti olarak kur…* ile de kurulup kaldırılabilir. Program pencere olarak çalışırken saatin yanındaki **tepsi simgesi** gateway'in durumunu gösterir; menüsünden arayüz açılır, gateway başlatılır/durdurulur, programdan çıkılır.

**E-posta bildirimleri:** *Ayarlar → E-posta bildirimleri*: bir nesne alarma veya arızaya girdiğinde, alarm bittiğinde ve bir cihaz belirlenen süre cevap vermediğinde (ve yeniden cevap verdiğinde) e-posta gönderir. SMTP sunucusu (STARTTLS 587, TLS 465 veya güvenilir ağda şifresiz), kullanıcı adı/şifre, gönderen ve alıcılar girilir; birkaç saniye içinde gelen olaylar tek e-postada toplanır; **Test e-postası gönder** ayarları kontrol eder. Şifre proje dosyasında değil, yapılandırma klasöründeki `mail.json` dosyasında saklanır.

**Proje dosyası ve yedekler** (*Ayarlar*): tüm yapılandırma tek dosya olarak indirilir ve açılır; program günde bir kez ve her içe aktarma/geri yüklemeden önce otomatik yedek alır (son 30 yedek saklanır). Register listeleri CSV veya Excel'den içe aktarılır ve dışa aktarılır.

**Çok sayıda cihaz ve nokta:** cihaz sayfaları altıdan fazla cihazda tabloya geçer, Modbus cihazlarını bağlantıya göre doluluğuyla gruplar; her listede arama, filtre ve katlanan gruplar vardır. Aynı hatta aynı unit ID ikinci kez verilemez; cevap vermeyen cihaz çalışanları yavaşlatmaz. Genel bakış ve Durum ve tanılama sayfalarındaki yapılandırma kontrolü çakışmaları ve aşırı yüklü hatları gösterir.

**İlk kullanım:** ilk açılışta program iki dakikalık bir tur önerir; sağ üstteki **Kılavuz** düğmesi turu yeniden başlatır ve **Başlarken** sayfasını açar.

**Kendiliğinden toparlanma:** BACnet bağlantısı açılamazsa (bilgisayar açılırken ağ kartının adresi henüz yoksa), ağ kartının adresi giderse ya da MS/TP'nin USB-RS485 dönüştürücüsü çıkarılırsa bağlantı birkaç saniyede bir yeniden denenir; Modbus sunucusunun TCP portu ve seri portu da aynı şekilde geri gelir; gönderilemeyen e-postalar saklanıp sonra gönderilir. Program beklenmedik şekilde kapanırsa nedeni `logs/crash.log` dosyasına yazılır ve bir sonraki açılışta günlükte belirtilir.

**Windows ve kurulum paketi:** Kurulum paketi kod imzalı değildir. Akıllı Uygulama Denetimi (Smart App Control) açık olan Windows 11 bilgisayarlar onu çalıştırmayabilir; bunun için Akıllı Uygulama Denetimi'ni kapatmayın, kurulumsuz çalışan `.exe` dosyasını kullanın. Windows 11 yeni tepsi simgesini saatin yanındaki **^** okunun arkasına koyar; oradan görev çubuğuna sürükleyebilirsiniz. Yazılan değerler yeniden başlatmada saklanmaz.

**Lisans ve gizlilik:** Program, lisans sözleşmesine (`LICENSE.txt`, İngilizce) göre ücretsiz kullanılır ve olduğu gibi, garanti verilmeden sunulur. Gerçek cihazlara bağlamadan önce her yeni ayarı bir test düzeneğinde deneyin; programı can güvenliği sistemlerinde veya kritik işlevlerde kullanmayın. Program yayıncıya ya da başka birine veri göndermez (`PRIVACY.txt`). İletişim: MS, ms.nova61@icloud.com.
