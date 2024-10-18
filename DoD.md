
# Security
This section serves to list a (hopefully growing) list of security considerations for Fonetic.

- We store as little data as possible
- All user data is encrypted at rest and in transit
- User data is in transit as little as possible. 
- User data is anonymised before leaving our (local) systems
- Local hardware (that is not a standalone device owned by a user) has anti-theft/tampering protection (e.g geofencing using a GPS module, network connectivity fallback using a 3g modem for verification)


## data verification
There are always things that should be verified offsite. For this we could use a VPN protected connection to a C2C server owned by us. Verification fails if the VPN connection is down, causing the device to enter a maintanance state (while continuing to try and reconnect).

## Maintainance
Device maintainance should happen OTA as much as possible to reduce operating costs. However, elevated operations(initial setup, legally required data exfiltration) should happen on-site. To secure these operations, standalone devices should require custom programming hardware to interface with, respond on as few software interfaces as possible (that aren't hardcoded, of course), and require that the C2C server acknowledges the maintainance operation. 

> note idea on how to do that:
> when a device needs maintainance, it only tries to connect to the C2C server using a physical ethernet interface. The interface is set to a static IP address which is determined on initial setup by the C2C server based on the device serial number. When the time for maintainance comes, the field engineer requests the IP to connect on from the C2C server. After connecting, the device determines that it is in maintainance mode and negotiates the password to be used for the SSH connection the field engineer can use for the session to log into the device.