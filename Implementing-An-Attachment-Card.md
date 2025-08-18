To implement an Attachment card:
1. If not done already, make sure the image for the card is stored at the proper [[location | Folder-Structure]]. Ensure that the image is [[sized correctly | Image-Requirements ]].
1. Create a new PHP file in the proper [[location | Folder-Structure]].
1. In the new PHP file, create a class with the [[proper name | Class-Naming]]. 
1. If the card is a city card, it must extend the CityAttachment class.
1. If the card is a faction deck card, it must extend the FactionAttachment class.
1. Using the card as a reference, set the properties of the new class as illustrated below.
1. Ensure that `parent::__construct()` is called from your constructor.
1. Add any passive or forced reaction code.
1. Add any necessary Action classes.
1. Add any necessary Reaction classes.
1. Add any necessary Technique classes.
1. Add any necessary Maneuver classes.
1. Make sure any zombie state transitions exist for all states that require a user input.  See ZombieTrait.php.

Below is the Attachment card _Eager Blade_ and its basic class definition - the code for the effects still need to be added.

<img src="https://github.com/user-attachments/assets/02a76577-87e2-40df-8c93-34987e1ec0fe" width="500px">

```
<?php
namespace Bga\Games\SeventhSeaCityOfFiveSails\cards\_7s5s;

use Bga\Games\SeventhSeaCityOfFiveSails\cards\CityAttachment;

class _01195 extends CityAttachment
{
    public function __construct()
    {
        parent::__construct();

        $this->Name = 'Eager Blade';
        $this->Image = "img/cards/7s5s/195.jpg";
        $this->ExpansionName = "_7s5s";
        $this->ExpansionNumber = 1;
        $this->CardNumber = 195;
        
        $this->CityCardNumber = 19;
        $this->WealthCost = 1;

        $this->ResolveModifier = 0;
        $this->CombatModifier = 1;
        $this->FinesseModifier = 0;
        $this->InfluenceModifier = 0;

        $this->Traits = [
            'Corruption',
            'Weapon',
            'Melee',
            'Sword',
            'Unique',
        ];
    }
}
```
