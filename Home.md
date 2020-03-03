# Concept of use

abStartupManager is targetted for use under Ubuntu. The intent is that it is run at start-up. 

When first executed abStartupManager will attempt to connect to a VPN using *openvpn*. The User must define a default 'profile' (list of ovpn files) that abStartupManager should use during start-up. abStartupManager will try every connection in the default list until a successful connection is made. When a connection to VPN is successfully made abStartupManager will execute a user defined script (if specified). Thereafter, abStartupManager will monitor the state of the VPN connection; if dropped, abStartupManager will try to reconnect using the next connection in the default list (and cycle through the list until a successful connection is made).

abStartupManager works by running certain system programs (including openvpn) but is expected to be executed as a normal user (not super user) accordingly you must setup permissions such that abStartupManager can execute the system programs as required

abStartupManager appears as an icon on the screen and sits 'on top' of other windows.

The user may define any number of other profiles. These could equate to different VPN providers or geographical regions. The user can switch between profiles during a session. abStartupManager will always revert to the default profile on restart.

If a VPN disconnection happens abStartupManager will send an email if configured to do so.

The user can quit abStartupManager at any time and can choose to disconnect the vpn or not when doing this.

The user can shutdown the system using abStartupManager if required, if so, abStartupManager will execute a shutdown script prior to shutdown (if configured to do so).

# Getting Started

Prior to running abStartupManager for the first time the user must ensure that *openvpn* is installed on the system and create an "auth-user-pass" file.

To install *openvpn* execute the following command:

> $ sudo apt install openvpn

The "auth-user-pass" file should contain the the following information.

```
1st line of text file:   Enter only your account username
2nd line of text file:   Enter only your account password
```
abStartupManager is intended to run as a normal user but use some commands that require *sudo* rights. the file */etc/sudoers* could be modified to allow the user running abStartupManager the necessary permissions as follows:

> $ sudo visudo

Add the following lines

```
  USER ALL=(root) NOPASSWD: /usr/sbin/openvpn
  USER ALL=(root) NOPASSWD: /usr/bin/killall
  USER ALL=(root) NOPASSWD: /sbin/shutdown
```

Change *USER* to the user you wish to add the permission

If you choose to run abStartupManager as from Ubuntu *Startup Applications* then, in keeping with any program that requires X to be initialised before running you should use a command similar to

```
/bin/bash -c "sleep 15 && /usr/bin/abStartupManager"
```

On running abStartupManager the user should right click the program icon which appears on the screen, select settings, define the default profile and location of the "auth-user-pass" file.