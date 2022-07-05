# Writing an addon for MedMACROS

MedMACROS addons are simply AHK scripts that follow a specific function and variable name structure. That way, the main script can load custom AHK code following specific triggers.

Because of the way the addon routine is currently set up, all function names must be used. _Return_ can be added to any functions that won't be used.

A blank template is provided, along with explanations for each function.