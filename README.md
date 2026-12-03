# Intercept Ctrl+W in Chromium (an Extension)

## The original extension
A Chromium extension to overwrite the `Ctrl + W` shortcut from closing the active tab. Also, it will trigger a keyboard event which allows you to use the `Ctrl + W` key combination in your websites.

## This fork's divergence
[By default](https://github.com/janispritzkau/chrome-prevent-ctrl-w) the extension protects *all tabs* in *all windows*.

This fork preserves the original purpose of crtl+w while protecting only iDRAC virtual console tabs: if the hostname contains `ilo`, the URL contains `restgui/vconsole`, and the title contains `PowerEdge`, `Ctrl + W` does nothing, but in every other tab it works as usual. Finally your bash muscle memory is not driving you mad ;)

To change which tabs are protected, edit `PROTECTED_URL` and `PROTECTED_TITLE` at the top of `background.js`. Hardcoded is ugly, but allows for
matching hostnames/subdomains/networks anyway, and keeps the extension very lean.

## Install and setup

1. Navigate to `chrome://extensions`, enable "Developer mode"

2. Click `Load unpacked`

3. Select folder for this repository

4. Navigate to `chrome://extensions/shortcuts` 

5. Overwrite desired shortcuts (see image below)

For iDRAC window protection entering "Ctrl+W" into "Prevent closing active tab" is sufficient.

![Extension shortcuts](extension-shortcuts.png)
