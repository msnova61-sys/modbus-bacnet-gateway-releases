<p align="center">
  <img src="docs/icon.png" width="96" height="96" alt="Modbus BACnet Gateway icon">
</p>

<h1 align="center">Modbus BACnet Gateway</h1>

<p align="center">
  <b>Connect Modbus devices and BACnet building automation on an ordinary Windows PC.</b><br>
  Point by point, in both directions, from a clear web interface. Free to use.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download for Windows</b></a> ·
  <a href="USER-GUIDE.md">User guide</a> ·
  <a href="CHANGELOG.md">What's new</a> ·
  <a href="LICENSE.txt">License</a>
</p>

![The overview of Modbus BACnet Gateway with the demo running](docs/screenshots/overview.png)

## What it does

Modbus BACnet Gateway turns a Windows computer into a gateway between Modbus and BACnet. It has three sides, and you decide point by point what goes where between them:

- **Modbus devices** such as meters, drives, controllers and PLCs, over **Modbus TCP** or **RS485** (RTU, ASCII, RTU over TCP).
- **This computer as a BACnet device** of its own, with its own objects, for a building management system to read and command.
- **Other BACnet devices** on the network, read and written by the gateway.

A Modbus register and an object of another BACnet device can also be linked directly.

```mermaid
flowchart LR
  D["Modbus devices<br/>meters · drives · controllers"] <-->|"Modbus TCP · RS485"| G
  P["PLC or SCADA"] <-->|"Modbus server"| G
  G(["<b>Modbus BACnet Gateway</b><br/>on a Windows PC"])
  G <-->|"its own BACnet device<br/>objects · COV · alarms · trends"| M["Building management system"]
  G <-->|"reads and writes"| B["Other BACnet devices"]
```

## Highlights

- **Modbus → BACnet:** registers of Modbus devices appear as objects of this computer's BACnet device, with scaling, data types, byte orders, bit masks and inverted binaries. Commands from BACnet are written back to the register.
- **BACnet → Modbus:** objects of BACnet devices appear as registers of the gateway's Modbus server, for a PLC or SCADA system to read and write.
- **Direct links** between a Modbus register and an object of another BACnet device, in the direction you choose.
- **A real BACnet device:** Who-Is, ReadProperty(Multiple), WriteProperty with priorities, **COV** subscriptions, **intrinsic alarms** with notification classes and acknowledgement, **Trend Log** objects with ReadRange, foreign device registration, and the computer as a **BBMD**. BACnet/IP and MS/TP.
- **Trends:** the history of any object as a chart, kept on disk and exported as CSV.
- **Built for larger sites:** dozens of devices and thousands of points with search, filters, grouped lists, address and unit ID clash checks, and the load of every RS485 line.
- **Projects and lists:** the whole configuration as one file, automatic daily backups, and Excel (`.xlsx`) or CSV lists of registers and BACnet points.
- **Users and sign-in** with three roles (administrator, operator, viewer), an audit log of who changed what, and **HTTPS** for access from other computers.
- **Windows installer, Windows service and tray icon:** run the gateway from the start of Windows, without anyone signed in.
- **E-mail notifications** of alarms and of devices that stop answering.
- **Nine languages:** English, Turkish, German, Spanish, French, Russian, Italian, Portuguese (Brazil) and Arabic (right to left).
- **A demo without hardware:** one click sets up a simulated Modbus device and a simulated BACnet device, maps their points in both directions and starts the gateway.
- **Private by design:** no account, no cloud, no telemetry. Everything stays on your computer.

## Screenshots

| | |
|---|---|
| ![Modbus registers published as BACnet objects](docs/screenshots/mapping-to-bacnet.png) <br> **Modbus → BACnet:** registers published as objects | ![BACnet objects offered as Modbus registers](docs/screenshots/mapping-to-modbus.png) <br> **BACnet → Modbus:** objects offered as registers |
| ![The objects of this computer's BACnet device](docs/screenshots/local-device.png) <br> **Local BACnet device:** objects, live values, alarms, COV | ![Choosing objects of a BACnet device](docs/screenshots/choose-objects.png) <br> **Choosing objects** of a BACnet device |
| ![Live values of Modbus devices](docs/screenshots/live-values.png) <br> **Modbus values:** read and write live | ![Trends of BACnet objects](docs/screenshots/trends.png) <br> **Trends**, also as BACnet Trend Log objects |
| ![BACnet device and network settings](docs/screenshots/device-network.png) <br> **Device and network:** instance, BACnet/IP, MS/TP, BBMD | ![Alarms and notification classes](docs/screenshots/alarms.png) <br> **Alarms** and notification classes |

## Download and install

You need **64-bit Windows 10 or 11** (x64) and a web browser. For RS485, a USB-RS485 adapter.

1. Open the [latest release](../../releases/latest) and download one of:
   - `modbus-bacnet-gateway_<version>_windows_amd64_setup.exe`: the **installer**, with Start menu shortcut, firewall rule and, if you like, the Windows service;
   - `modbus-bacnet-gateway_<version>_windows_amd64.exe`: the **program alone**, which runs without installation.
2. Optionally, check the download against the SHA-256 values in the release notes (also in the `…_SHA256SUMS.txt` file of the release). In PowerShell:
   ```powershell
   Get-FileHash .\modbus-bacnet-gateway_0.7.0_windows_amd64_setup.exe -Algorithm SHA256
   ```
3. Start it. Your browser opens `http://127.0.0.1:8503`. Read and accept the license agreement, then press **Try the demo**, or add your first Modbus device.

The [user guide](USER-GUIDE.md) explains every page, the Windows service, remote access, users, e-mail and the command line.

### If Windows warns you

The program and its installer are **not code-signed yet**, so Windows may be cautious about them:

- **Microsoft Defender SmartScreen** may show *Windows protected your PC*. Make sure that you downloaded the file from this page and that its SHA-256 matches the value in the release notes, then choose **More info → Run anyway**.
- **Smart App Control** (Windows 11) may block the unsigned installer (*An Application Control policy has blocked this file*). Please do not switch Smart App Control off for it: use the program alone (`…_windows_amd64.exe`) instead, which needs no installation.

## Before you connect equipment

The gateway reads and **writes** values of the devices you connect. Try every new setting on a test setup first, keep backups of your configuration, protect your Modbus and BACnet networks (the protocols have no passwords of their own), and do not use the program for life-safety or other critical functions. The program is provided as is, without warranty; see the [license agreement](LICENSE.txt).

## License

Modbus BACnet Gateway is **free to use**, also commercially, under its [end user license agreement](LICENSE.txt). It is not open source: the source code is not published, and the program may not be sold, modified or redistributed except as the agreement allows. Please link to this page to share it.

- [LICENSE.txt](LICENSE.txt): the end user license agreement, also shown by the installer and on the first start.
- [PRIVACY.txt](PRIVACY.txt): the program sends no data to anyone, has no telemetry and does not check for updates.
- [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt): the open-source components and their licenses.
- [SECURITY.md](SECURITY.md): how to report a security problem.

## Trademarks

Modbus is a registered trademark of Schneider Electric USA, Inc. BACnet is a registered trademark of ASHRAE. Windows is a trademark of the Microsoft group of companies. Modbus BACnet Gateway is an independent product. It is not affiliated with, endorsed or certified by ASHRAE, BACnet International (BTL), the Modbus Organization, Schneider Electric or Microsoft.

## Contact

MS · [ms.nova61@icloud.com](mailto:ms.nova61@icloud.com)

Questions, suggestions and reports are welcome by e-mail. Support is given when time allows; there is no obligation to provide it.

---

<details>
<summary><b>Türkçe</b></summary>

**Modbus BACnet Gateway**, sıradan bir Windows bilgisayarını Modbus ile BACnet arasında bir gateway'e dönüştürür. Modbus cihazlarını (TCP veya RS485), bilgisayarın kendi BACnet cihazını ve ağdaki diğer BACnet cihazlarını nokta nokta, iki yönde birbirine bağlarsınız. Arayüz web tarayıcısında açılır ve dokuz dilde kullanılabilir (Türkçe dahil). Ücretsizdir.

**Kurulum:** [Son sürüm](../../releases/latest) sayfasından `…_windows_amd64_setup.exe` (kurulum) veya `…_windows_amd64.exe` (kurulumsuz program) dosyasını indirin ve çalıştırın. Tarayıcıda `http://127.0.0.1:8503` açılır; lisans sözleşmesini kabul edin, dili sağ üstteki küre düğmesinden Türkçe yapın ve **Demoyu dene** ile donanımsız deneyin.

**Windows uyarısı:** Dosyalar henüz kod imzalı değildir. SmartScreen uyarı verirse dosyanın bu sayfadan indirildiğini ve SHA-256 değerinin sürüm notlarındaki değerle aynı olduğunu kontrol edip **Ek bilgi → Yine de çalıştır** seçin. Akıllı Uygulama Denetimi kurulum dosyasını engellerse onu kapatmayın; kurulumsuz `.exe` dosyasını kullanın.

**Önemli:** Gateway bağladığınız cihazlara değer yazar. Her yeni ayarı önce bir test düzeneğinde deneyin ve programı can güvenliği sistemlerinde veya kritik işlevlerde kullanmayın. Program olduğu gibi, garanti verilmeden sunulur; ayrıntılar [lisans sözleşmesindedir](LICENSE.txt) (İngilizce metin geçerlidir).

İletişim: MS · ms.nova61@icloud.com

</details>

© 2026 MS. All rights reserved.
