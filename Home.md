# Welcome to the notifications-center-docs wiki!

# Feedback reporting
The goal of this beta testing phase is to allow partners to consult existing operational alerts, act on alerts and manage emails notifications using the AMRIT Dashboard.

We would need feedback on all parts of the system, including: alert format (are any attributes missing?), the alerts dashboard user experience, managing subscriptions, etc.

Please report your feedback on the notification center here : https://github.com/orgs/amrit-eu/projects/2 

You can also send an email to : 
-	[Yvan.lubac@euro-argo.eu](mailto:Yvan.lubac@euro-argo.eu)
-	[Romain.cancouet@euro-argo.eu](mailto:Romain.cancouet@euro-argo.eu)
-	[tlatter@wmo.int](mailto:tlatter@wmo.int)

Note that only a set of pre-defined alerts (and alerts severity) from Argo floats are published on this system for the moment. Please contact us should you envisage other alerts could be provided by your institute. This could concern other platforms, data quality, etc.

# Connection to Ifremer ‘s intranet
This step will be necessary until the system has been publicly deployed. Only identified users can connect to Ifremer's intranet.

You need to use VPN Ifremer Ivanti Secure Access.

[List of platform](https://help.ivanti.com/ps/help/en_US/ISAC/22.X/spg-22.X/platform-and-browser-compatibility.htm)(OS/browser) compatible with Ivanti.
## Download and install ivanti
From [Ifremer website](https://cloud.ifremer.fr/index.php/s/WC9GArY8Eo51yZE), you can download the Ivanti Secure Access client :
- Windows 64 bits : PulseSecure.x64.msi
- Mac OS X 64 bits : PulseSecure.dmg
- Linux : Package amd/deb : pulsecure_<version>_amd64.deb / Package rpm : pulsecure_<version>_x86_64.rpm

You can follow the [editor manual](https://help.ivanti.com/ps/help/en_US/ISAC/vNow/linux-qsg/installing-client.htm) to install it. Be aware of [special requirements](https://forums.ivanti.com/s/article/isac-client-support-ubuntu-2404?language=en_US) for Ubuntu 24.04.
## VPN configuration and connection with WINDOWS/MAC
- Start Ivanti Secure Access client
- Add a new connection with the "+" and write the server's URL : https://domicile.ifremer.fr/vpn
- Click "Add", then "Connexion" 
<img width="355" height="419" alt="image" src="https://github.com/user-attachments/assets/89479834-91dc-4389-b60e-83f0b9080ca0" />

- Enter your ifremer extranet credentials : 
<img width="238" height="155" alt="image" src="https://github.com/user-attachments/assets/4d5c3a0a-40d9-455a-9747-0f556cd0b1c0" />

- You should be connected and able to access https://amrit-dashboard.isival.ifremer.fr/ ! 
<img width="496" height="171" alt="image" src="https://github.com/user-attachments/assets/00d1100d-6041-4575-88f7-230b1976467b" />

At the end of use click "disconnect"
## VPN configuration and connection with LINUX
Under Linux, you can set up the VPN from the command line or via a graphical interface similar to the Windows/Mac mode.

Command line (depending on OS) :  
- /usr/local/pulse/PulseClient.sh -h domicile.ifremer.fr -U https://domicile.ifremer.fr/vpn -r VPN-Ifremer -u your_extranet_login
or :  
- /usr/local/pulse/PulseClient_x86_64.sh -h domicile.ifremer.fr -U https://domicile.ifremer.fr/vpn -r VPN-Ifremer -u your_extranet_login
or (Ubuntu 20.04) : 
- /opt/pulsesecure/bin/pulselauncher -U https://domicile.ifremer.fr/vpn -r VPN-Ifremer -u your_extranet_login

You should be connected and able to access https://amrit-dashboard.isival.ifremer.fr/ ! 

Ctrl + c to end VPN connection.
