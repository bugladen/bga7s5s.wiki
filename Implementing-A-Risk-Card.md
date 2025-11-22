To implement a Risk card:
1. If not done already, make sure the image for the card is stored at the proper [[location | Folder-Structure]]. Ensure that the image is [[sized correctly | Image-Requirements ]].
1. Create a new PHP file in the proper [[location | Folder-Structure]].
1. In the new PHP file, create a class with the [[proper name | Class-Naming]]. 
1. If the card is a city card, it must extend the Risk class.
1. Using the card as a reference, set the properties of the new class as illustrated below.
1. Ensure that `parent::__construct()` is called from your constructor.
1. Add any passive or forced reaction code.
1. Add any necessary Action classes.
1. Add any necessary Reaction classes.
1. Add any necessary Technique classes.
1. Add any necessary Maneuver classes.
1. Make sure any zombie state transitions exist for all states that require a user input.  See ZombieTrait.php.
1. If the Risk will contain an Action that specifically says "target" then you must implement the IAmARiskThatTargetsCharacters interface.

Below is the Risk card _Not Today_ and its basic class definition - the code for the effects still need to be added.

<img src="https://github.com/user-attachments/assets/f0f9dc24-94de-4154-a833-59e8a64b3617" width="500px">

```
<?php

namespace Bga\Games\SeventhSeaCityOfFiveSails\cards\_7s5s;

use Bga\Games\SeventhSeaCityOfFiveSails\cards\Risk;

class _01169 extends Risk
{
    public function __construct()
    {
        parent::__construct();

        $this->Name = "Not Today";
        $this->Image = "img/cards/7s5s/169.jpg";
        $this->ExpansionName = "_7s5s";
        $this->ExpansionNumber = 1;
        
        $this->WealthCost = 0;
        $this->Riposte = 0;
        $this->Parry = 5;
        $this->Thrust = 0;

        $this->Traits = [
            'Ad Hoc',
        ];
    }
}
```
