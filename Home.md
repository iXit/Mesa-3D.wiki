Welcome to the Nine/Mesa-3D wiki!
(Copy/rewrite from https://wiki.ixit.cz/ made by Uramekus for be more objective and easier to get information about nine for those who do not know the wiki)


**What is nine?**

Nine is a Gallium D3D9 state tracker, just a implementation of Directx9 graphic API to Gallium in order to have more performance/less compatibility problems comparing to the default wined3d, or even more native graphic rendering on virtual machines running windows.

Most opensource drivers were migrated to Gallium framework. Thanks to Gallium framework is possible simply extend all drivers, by state trackers (ST) with different functionality.
Each graphical API by which a device driver is being addressed has its own State Tracker, e.g. there is a Gallium3D State Tracker for OpenGL and a different one for Direct3D or GLX. Each State Tracker contains an implementation of the Gallium3D State Tracker Interface, and is unique, this means is shared by all existent Gallium3D device drivers.

![basically, Gallium does this.](http://igortrindade.files.wordpress.com/2010/06/diagram1.jpeg)

**What do I need to run Nine?**

Basically, you need a opensource driver, a patched mesa, a patched wine and a compatible card.
actually we have some compatibility issues with a lot of cards (eg: those who only run pixel shader 2.0)
and we do not have a large database about wich card gonna run nine ([Info About known and supported hardware](https://wiki.ixit.cz/d3d9_supported_hardware))

**So, how I can get nine?**

You can use precompiled packages in ubuntu and debian, we already have a package for patched mesa on AUR for Archlinux, and Gentoo have the ixit overlay with patched wine and mesa.

For more information please visit : [Ixit Wiki](https://wiki.ixit.cz/).

**Bugreports**

Please always include the WINE version, and MESA version as well as the card you are using.
Try to generate a backtrace or provide a MESA debug log.
You can use apitrace to record the game and playback the GPU commands on other machines, helping developers that doesn't have access to the game.

Additional information:
Does it happen on other vendors ? - Nividia, AMD, LLVMPIPE ?
Does it happen on wine staging ? - Is it a staging bug ?
Does it happen on vanilla wine ? - Is it a wine bug ?
How does it look on Windows ? - Is it a game bug ?
Is it a regression ?