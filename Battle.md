The most important (and most complex) part of the **Game**. Made up of lots of moving parts, it can be easy to get lost in all of the interconnecting files and sub-structures that make up the **Battle** system.

## DIGIBEETLE
The **DigiBeetle** Menu pops up as soon as a **Battle** starts and includes the following:
- **DGMN** - Goes to the **DGMN** Menu and skips any **DigiBeetle** action
- **Cannon** - Opens the Item Menu to select an Item to be used
- **Run** - Escape from a Battle (see ______ page for more info on how escape works)

### CANNON
The Cannon is the most important part of the **DigiBeetle** in Battle. It is similar to an Item Menu from other RPGs. It allows you to choose an Item from your DigiBeetle's Tool Box and use it.

#### CANNON MANAGER
Similar to the Attack Manager, the Cannon Manager handles what happens after you select an Item and a Target. Much simpler than the Attack Manager, but handles the effect tree, to call the correct methods to heal, deal damage, boost stat, etc. It also handles running the animation and writing the messaging for the Cannon shot.
#### CANNON CANVAS
Strictly used for Animating the Cannon's Effect (ie, healing sparkles, damage effects), does not handle the messaging printed when using an Item.