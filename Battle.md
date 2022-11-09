The most important (and most complex) part of the **Game**. Made up of lots of moving parts, it can be easy to get lost in all of the interconnecting files and sub-structures that make up the **Battle** system.

## DigiBeetle
The **DigiBeetle** Menu pops up as soon as a **Battle** starts and includes the following:
- **DGMN** - Goes to the **DGMN** Menu and skips any **DigiBeetle** action
- **Cannon** - Opens the Item Menu to select an Item to be used
- **Run** - Escape from a Battle (see the [Run Subsection](https://github.com/krillmeat/dgmn_tower-of-ruin/wiki/Battle#run) for more info on how escape works)

### Cannon
The Cannon is the most important part of the **DigiBeetle** in Battle. It is similar to an Item Menu from other RPGs. It allows you to choose an Item from your DigiBeetle's Tool Box and use it.

#### Cannon Manager
Similar to the Attack Manager, the Cannon Manager handles what happens after you select an Item and a Target. Much simpler than the Attack Manager, but handles the effect tree, to call the correct methods to heal, deal damage, boost stat, etc. It also handles running the animation and writing the messaging for the Cannon shot.
#### Cannon Canvas
Strictly used for Animating the Cannon's Effect (ie, healing sparkles, damage effects), does not handle the messaging printed when using an Item.

### Run
Attempts to Escape the Battle. If this fails, you lose you DigiBeetle action, but you do not lose your DGMN Action. Running is based on the Tires on your DigiBeetle, compared against the sum of the enemy party's Stages. 

## DGMN
After a Cannon option has been chosen, the **DGMN** menu is launched, with the following options:
- **Attack** - Opens the Attack List
- **Defend** - Skips the DGMN's turn and reduces Damage during the next turn in half
- **Stats** - Launches the Stats Menu for your DGMN

### Attack
If the Battle is the most complex part of the Game, the Attack is the most complex part of the Battle. So much goes into this that it should probably have its own page, so I might move this later.