To implement a Character card:
1. If not done already, make sure the image for the card is stored at the proper [[location | Folder-Structure]]. Ensure that the image is [[sized correctly | Image-Requirements ]].
1. Create a new PHP file in the proper [[location | Folder-Structure]].
1. In the new PHP file, create a class with the [[proper name | Class-Naming]]. It must extend the Character class.
1. Using the card as a reference, set the properties of the new class as illustrated below.
1. Ensure that `parent::__construct()` is called from your constructor.
1. Add any passive or forced reaction code.
1. Add any necessary Action classes.
1. Add any necessary Reaction classes.
1. Add any necessary Technique classes.
1. Add any necessary Maneuver classes.
1. Make sure any zombie state transitions exist for all states that require a user input.  See ZombieTrait.php.

Below is the Character card _Maya de la Rioja_ and her basic class definition - the code for her Action and Technique still need to be added.

<img src="https://github.com/user-attachments/assets/bbb661a2-debe-443d-8c59-6579dc3632c1" width="500px">

```
<?php

namespace Bga\Games\SeventhSeaCityOfFiveSails\cards\_7s5s;

use Bga\Games\SeventhSeaCityOfFiveSails\cards\Character;

class _01093 extends Character
{
    public function __construct()
    {
        parent::__construct();

        $this->Name = "Maya De La Rioja";
        $this->Image = "img/cards/7s5s/093.jpg";
        $this->ExpansionName = "_7s5s";
        $this->ExpansionNumber = 1;
        $this->CardNumber = 93;

        $this->Faction = "Castille";
        $this->Title = "Amoral Compass";
        $this->Resolve = 5;
        $this->Combat = 3;
        $this->Finesse = 2;       
        $this->Influence = 1;

        $this->resetModifiedCharacterStats();

        $this->Traits = [
            "Duelist",
            "Pirate",
            "Castille",
        ];
    }
}
```
