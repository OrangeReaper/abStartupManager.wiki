The user should configure the settings as required for their particular use. The settings are described below

## abortIf (Default="TLS Error,Restart pause") **TO BE REMOVED**

Comma separated list of strings. If any of these strings appears in the openVPN output then abStartupManager will interpret this as a disconnection event, will disconnect the current connection and try the next connection in the current profile. 

## vpnNetworkInterfaceName (Default=tun0)

Specify the VPN connection name to look for to determine if VPN connection is alive (or not).

## pollVPNEvery (Default=5000ms)

How often to check if the VPN Connection is alive.

## pingAddr (Default=8.8.8.8)

Address to ping to find out if VPN is connected (**Must be inaccessible when VPN is disconnected.** Use firewall (or iptables) to block access to internet except through VPN Tunnel. [Example Here](https://github.com/OrangeReaper/abStartupManager/wiki/Some-notes-on-Ubuntu-Desktop-Security))

**Recommend this setting is < 20% of vpnAlarmAfter**

## iconSize (Default=50)

The size of the icon displayed on the screen.

## vpnAlarmAfter (Default=30seconds)  **TO BE REMOVED**

Timeout value. If VPN remains unconnected for this time then give up on the current ovpn file and try another.

## openVPNCmd (Default=/usr/sbin/openvpn)

The location of openvpn on your system.

## authFile (No Default)

**(required)** location of the "auth-user-pass" file.

## onFirstConnectRunDetached (No Default)

Script to run when VPN is connected for the first time.

## beforeShutdownRunInWindow (No Default)

Script to run before executing shutdown command (shutdownCmd).

## shutdownCmd (Default=sudo /sbin/shutdown -P now)

The actual command to be executed to shutdown the system.

## emailer settings

The following settings should be configured if the user wishes email alerts to be sent when (unwanted) VPN disconnections happen.

### smtpUser (No Default)

Username used to login to your chosen smtp server.

### smtpPassword (No Default)

Password used to login to your chosen smtp server.

### recipientEmail (No Default)

The email address to send notifications to.

### recipientName (No Default)

The name of the recipient at the above email address.

### smtpServer (Default=smtp.gmail.com)

The address of your chosen smtp server.