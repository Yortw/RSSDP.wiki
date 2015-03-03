# Frequently Asked Questions

## Why doesn't my device show in Windows Explorer?
We're not experts in what Windows Explorer does or doesn't do, but we have noticed a few issues with regards to getting devices published by RSSDP to show in it's network area. 

* Windows Explorer seems to only show certain device types. We're not sure if there is a specific list or if it is any device from the UPnP device schema but if you're using a custom device type and/or schema you're out of luck. If you publish a basic device (full device type = **urn:schemas-upnp-org:device:Basic:1**) then it should appear.

* Your XML device description document must be accessible via the URL published in your notifications and search results. This is generally true for most SSDP clients, but it's worth pointing out/double checking.

* Ensure the SupportPnpRootDevice property of the device publisher object is set to true. This forces the system to do some things that don't appear (to us at least) to be part of the SSDP specification, but Windows Explorer relies on.

* Try explicitly refreshing the network node in the Windows Explorer view.

## I get notifications but no search results, why?

The most likely cause is the local port you have specified for use by the device locator is in use by another application or service. This is particularly common when port 1900 is used. This is the port reserved for SSDP broadcasts and is often chosen by people for their unicast search port as well. Unfortunately, at least on Windows, if something else (like the Windows SSDP service) has that port open then the search responses sent to that unicast port may be swallowed before reaching your application. Our suggestion is NOT to specify a local port for the device locator, allow the system to choose an unused port to avoid conflicts.
