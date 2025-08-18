To implement a Leader card:
1. If not done already, make sure the image for the card is stored at the proper [[location | Folder-Structure]]. Ensure that the image is [[sized correctly | Image-Requirements ]].
1. Create a new PHP file in the proper [[location | Folder-Structure]].
1. In the new PHP file, create a class with the [[proper name | Class-Naming]]. It must extend the Leader class.
1. Using the card as a reference, set the properties of the new class as illustrated below.
1. Ensure that `parent::__construct()` is called from your constructor.
1. Add any passive or forced reaction code.
1. Add any necessary Action classes.
1. Add any necessary Reaction classes.
1. Add any necessary Technique classes.
1. Add any necessary Maneuver classes.
1. Make sure any zombie state transitions exist for all states that require a user input.  See ZombieTrait.php.

Below is the Leader card _Soline El Gato_ and its basic class definition - the code for the effects and Reaction still need to be added.

<img src="https://github.com/user-attachments/assets/66b45e11-6ca6-4037-bc09-fa01a4e078e0" width="500px">

```
<?php

namespace Bga\Games\SeventhSeaCityOfFiveSails\cards\_7s5s;

use Bga\Games\SeventhSeaCityOfFiveSails\cards\Leader;

class _01089 extends Leader
{
    public function __construct()
    {
        parent::__construct();

        $this->Name = "Soline El Gato";
        $this->Image = "img/cards/7s5s/089.jpg";
        $this->ExpansionName = "_7";
        $this->ExpansionNumber = 1;
        $this->CardNumber = 89;

        $this->Faction = "Castille";
        $this->Title = "Prince of Thieves";
        $this->Resolve = 7;
        $this->Combat = 3;
        $this->Finesse = 2;
        $this->Influence = 2;
        $this->CrewCap = 6;
        $this->Panache = 6;

        $this->resetModifiedCharacterStats();
        
        $this->ModifiedCrewCap = $this->CrewCap;
        $this->ModifiedPanache = $this->Panache;

        $this->Traits = [
            "Leader",
            "Pirate",
            "Scoundrel",
            "Castille",
        ];
    }

}
```
