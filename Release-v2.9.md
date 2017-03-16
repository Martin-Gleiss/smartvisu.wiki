# Migration to v2.9

_**This articel is still under development, so the list of required changes is not completed.**_

First of all: It is likely that you don't have to change anything immediately, as compatibility was a concern while developping v2.9. But be aware of the deprecated widgets and services as they may be removed in later versions.  

The most probable cause for unpredictable problems is the update of jQuery Mobile to version 1.4.5. So if you use jQuery Mobile widgets in your pages and notice any issues please consult the [jQuery Mobile 1.4 Upgrade Guide](https://jquerymobile.com/upgrade-guide/1.4/).

In following additional cases you have to make slight adjustments of your widget's call:
- If you use `basic.formula` to inject html code you have to pass 'html' as unit as html code will be encoded now. On this occassion you may also switch to `basic.print` as `basic.formula` is deprecated.
- Users of 3rd party `uzsu_icon` have to change to newly integrated `device.uzsuicon` as the popup in 3rd party version does not work with jQUery Mobile 1.4. Please mind the stripped of underline in widget name and the removed parameter designType (this depends now automatically on selected I/O-driver).

If you used any non-integrated widgets or services (as e.g. hiddenswitch widget or nextcloud calendar) please have a look at the changes below. There are lots of new widgets, features and possibilities. Some widgets are very powerfull and versatile now (namely basic.stateswitch and basic.symbol) thereby many use cases can be covered by them.

# What is new in Release v2.9
Changelog will follow. Please check [changelog.md](https://github.com/Martin-Gleiss/smartvisu/blob/develop/changelog.md) in develop branch for latest version.

