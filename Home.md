# Welcome to the Cottontown wiki!

1. Changing the tab bar to non-translucent

When I turned off the translucent attribute for the tab bar, the tableview and map view moved up the height of the tab bar.  Found some help here - <http://stackoverflow.com/questions/20979281/ios-7-tabbar-translucent-issue> .  In my case found I needed to set both Under Bottom Bars and Under Opaque Bars on both the tableview and map view split view controllers.

See also 4/5/2016 commit d734688dfe73def599d9b5d5c2df4b98ab6183fc
