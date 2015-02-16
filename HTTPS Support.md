Version 2.6+ introduces support for HTTPS.
Previous versions changed the protocol of the `notestoreUrl` setting to `HTTP`;
this was because Sublime Text 3's version of Python does not come with SSL support, a known problem that will maybe eventually fixed in later versions.
With the release of [Package Control v3](https://packagecontrol.io/news#2014-12-23-Package_Control_30_Released) SSL support is added by Package Control itself and made available to other packages.
This means that using HTTPS in the `notestoreUrl` is now allowed and this implies that the communication with Evernote's servers can be done over HTTPS instead of plain HTTP.

## How to switch to HTTPS

First, install/upgrade to [Package Control v3](https://packagecontrol.io/packages/Package%20Control). This step may need a ST restart.

If you are configuring the Evernote plugin for the first time (or using the `Reconfigure` command) support for HTTPS will be automatically detected.

If you already configured the plugin simply goto `Preferences > Package Settings > Evernote > Settings – User` and change the `noteStoreUrl` setting so the url starts with `https://` instead of `http://`. That's it!