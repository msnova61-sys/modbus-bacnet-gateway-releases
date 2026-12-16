# Security

## Reporting a security problem

If you find a security problem in Modbus BACnet Gateway, please write to **ms.nova61@icloud.com** with *Security* in the subject. Please include:

- the version of the program (*Settings → About*) and of Windows;
- what you found, and the steps that show it;
- what an attacker could do with it, as far as you know.

Please do not publish the problem before it has been looked at and, where possible, fixed. Reports are answered as soon as time allows. There is no bug bounty.

## Supported versions

Only the latest release is supported. Fixes are published as a new release on the [releases page](../../releases).

## Using the gateway safely

- **Download it only from this repository's releases**, and check the files against the SHA-256 values in the release notes.
- **Keep the user interface on this computer** (the default) unless you need access from elsewhere. Before you open it to the network (*Settings → Web access*), create users with passwords, and switch HTTPS on.
- **Protect the Modbus and BACnet networks.** Neither protocol has passwords of its own: anyone who reaches the gateway's Modbus server or BACnet port can read and, where you allow writing, write values. Keep these networks separate from the office network and the internet, with a firewall or VLANs.
- **Allow writing only where it is needed**, and try new settings on a test setup before you use them with equipment in operation.
- **Protect the configuration folder** (`%AppData%\ModbusBACnetGateway`): it holds the configuration, the password hashes of the users and, if e-mail is set up, the mail server's password.
