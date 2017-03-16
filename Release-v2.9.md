# Migration to v2.9

_**This articel is still under development, so the list of required changes is not completed.**_

First of all: It is likely that you don't have to change anything immediately, as compatibility was a concern while developping v2.9. But be aware of the deprecated widgets and services as they may be removed in later versions.  

### jQuery Mobile update
The most probable cause for unpredictable problems is the update of jQuery Mobile to version 1.4.5. So if you use jQuery Mobile widgets in your pages and notice any issues please consult the [jQuery Mobile 1.4 Upgrade Guide](https://jquerymobile.com/upgrade-guide/1.4/).

### Widget calls
In following additional cases you have to make slight adjustments of your widget's call:
- If you use `basic.formula` to inject html code you have to pass 'html' as unit as html code will be encoded now. On this occassion you may also switch to `basic.print` as `basic.formula` is deprecated.
- Users of 3rd party `uzsu_icon` have to change to newly integrated `device.uzsuicon` as the popup in 3rd party version does not work with jQuery Mobile 1.4. Please mind the stripped of underline in widget name and the removed parameter designType (this depends now automatically on selected I/O-driver).

### GoogleV3 calendar service
Users of calendar service `GoogleV3` (now called `Google API`) have to do some configuration changes, as the authorization has no longer to be done manually but is integrated on configuration page now.
1. If you update by calling `git pull` execute a `git checkout lib/calendar/service/googleV3.php` first to discard your manual changes of client ID etc. in code file.
2. On [Google Developer Console](https://console.developers.google.com/) new credentials of type **Webserver** have to be created. This is done by:
    1. Choose **Credentials** in menu on the left side.
    2. Click on **Create credentials** on top and select **Help me choose**.
    1. Open smartVISU configuration page in an other window and click on **Authorize** under  **Other Data Sources** -> **Calendar** (only visible if `Google API`is selected).
    4. Follow instructions in dialog starting at **step 6**.
3. In 2.8 calendars could get selected by entering the calendar ID in URL field. This is simplified to enter calendar display names comma-separated in field *Calendar*.  
***Warning***: If you don't enter any name, all your calendars are shown (before only your primary one was shown).

### Custom or 3rd party widgets
If you used any non-integrated widgets or services (as e.g. hiddenswitch widget or nextcloud calendar) please have a look at the changes below and the inline documentation. There are lots of new widgets, features and possibilities. Some widgets are very powerfull and versatile now (namely basic.stateswitch and basic.symbol) thereby many use cases can be covered by them.


# What is new in Release v2.9
Changelog will follow. Please check [changelog.md](https://github.com/Martin-Gleiss/smartvisu/blob/develop/changelog.md) in develop branch for latest version.

