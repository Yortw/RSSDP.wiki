# Frequently Asked Questions

## Why doesn't my device show in Windows Explorer?
We're not experts in what Windows Explorer does or doesn't do, but we have noticed a few issues with regards to getting devices published by RSSDP to show in it's network area. 

* Windows Explorer seems to only show certain device types. We're not sure if there is a specific list or if it is any device from the UPnP device schema but if you're using a custom device type and/or schema you're out of luck. If you publish a basic device (full device type = **urn:schemas-upnp-org:device:Basic:1**) then it should appear.

* Your XML device description document must be accessible via the URL published in your notifications and search results. This is generally true for most SSDP clients, but it's worth pointing out/double checking.

* Ensure the SupportPnpRootDevice property of the device publisher object is set to true. This forces the system to do some things that don't appear (to us at least) to be part of the SSDP specification, but Windows Explorer relies on.

* Try explicitly refreshing the network node in the Windows Explorer view.

## I get notifications but no search results, why?

The most likely cause is the local port you have specified for use by the device locator is in use by another application or service. This is particularly common when port 1900 is used. This is the port reserved for SSDP broadcasts and is often chosen by people for their unicast search port as well. Unfortunately, at least on Windows, if something else (like the Windows SSDP service) has that port open then the search responses sent to that unicast port may be swallowed before reaching your application. Our suggestion is NOT to specify a local port for the device locator, allow the system to choose an unused port to avoid conflicts.

## I can't create an SsdpDeviceLocator or SsdpDevicePublisher instance in my PCL - Why Not?

Almost all the code for locating and publishing devices is portable, but a small piece isn't. As a result the implementations of these classes are platform specific. The good news is you can reference the base class types from your PCL and have full access to the API exposed by these classes, just the same as you would from a platform specific project. Unfortunately, you can't actually create the instances in a PCL though. To work around this we suggest;

* Use dependency injection, this is usually a good idea anyway. Create the instances in your platform specific projects and pass them to your PCL code via the base class type. While not required, we suggest doing this with an IoC container. If you use a container you can even just register the type in the platform project, and the instance won't be created until your code requests it anyway. There really is no harm here.

* You could create your own instance class (inherit from the base class) with a constructor that takes an ISocketFactory implementation. Unfortunately the socket factory implementations really are platform specific, so while you can now create your concrete type from your PCL code you still need to 'inject' the socket instance... so you might as well have gone with option 1.

* You could use the [Bait and Switch technique](http://log.paulbetts.org/the-bait-and-switch-pcl-trick/). Had we known about this when we first created RSSDP we might have done this ourselves, but we didn't and we haven't yet. This technique would be fairly to implement yourself though. 

