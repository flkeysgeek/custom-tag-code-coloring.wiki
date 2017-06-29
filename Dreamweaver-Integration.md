# Dreamweaver Integration

- The Adobe base theme stored in main.js is renamed to DWmain.js -- it is never changed
- main.js is re-created as a wrapper for DWmain.js and with theme colors extracted from DWmain.js
- 2 additional files are added to theme folder
- - EZtheme-init.less called by @import added at top of new main.js
- - EZtheme-merge.less called by @import added at END of new main.js

## theme color properties

- common sense names similar to those used by DW CC 2015 

The DW menu: Edit > Preferences > Interface > edit theme works exactly the same except the new main.less file is opened and colors can be changed using the common sense propery names

- whenever main.js is updated Dreamweaver reloads main.less and uses the updated styles to format code view
- original base theme is loaded and merged with current color settings

