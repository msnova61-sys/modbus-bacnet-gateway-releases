# Changelog

## 0.7.0 (December 16, 2026): first public release

The first version published for everyone, free to use.

**What the program does**

- A gateway between **Modbus** (TCP, RS485 with RTU and ASCII, RTU over TCP) and **BACnet** (BACnet/IP and MS/TP) that runs on a Windows PC, with a web interface.
- **Modbus → BACnet:** registers of Modbus devices as objects of this computer's own BACnet device, with scaling, data types, byte orders, bit masks and inverted binaries; commands written back to the device.
- **BACnet → Modbus:** objects of BACnet devices as registers of the gateway's Modbus server, for a PLC or SCADA system.
- **Other BACnet devices on this computer's BACnet device**, objects of its own, and **direct links** between a Modbus register and an object of another BACnet device.
- **This computer's BACnet device:** COV subscriptions, intrinsic alarms with notification classes and acknowledgement, Trend Log objects with ReadRange, foreign device registration and BBMD.
- **Trends** with charts and CSV export; **status, diagnostics and log** pages; **project file, daily backups** and Excel or CSV lists.
- **Users and roles**, an **audit log**, **HTTPS** and access from other computers.
- **Windows installer, Windows service and tray icon**; **e-mail notifications** of alarms and of devices that stop answering.
- **Nine languages**, a guided tour, a *Getting started* page and a **demo** with simulated devices.

**New in this release**

- The **license agreement** is shown on the first start and must be accepted once; the installer shows it too. *Settings → About* names the publisher and opens the agreement, the privacy notice and the third-party notices.
- The interface **starts in English**; the first dialog and the globe button switch to the other eight languages.
- The **demo devices start only when you ask for the demo**, not with the program.
- The dialog that writes a value to a device asks to try new settings on a test setup first.
