To implement a scheme card:
1. If not done already, make sure the image for the card is stored at the proper [[location | Folder-Structure]]. Ensure that the image is [[sized correctly | Image-Requirements ]].
1. Create a new PHP file in the proper [[location | Folder-Structure]].
1. In the new PHP file, create a class with the [[proper name | Class-Naming]]. It must extend the Scheme class.
1. Using the card as a reference, set the properties of the new class as illustrated below.
1. Ensure that `parent::__construct()` is called from your constructor.
1. Add any passive or forced reaction code.
1. Add any necessary Action classes.
1. Add any necessary Reaction classes.
1. Make sure any zombie state transitions exist for all states that require a user input.  See ZombieTrait.php.

Below is the Scheme _Armed and Marshaled_ and its starting class definition - the code for the effects and Action still need to be added.

<img src="https://github.com/user-attachments/assets/d20d9a9c-e077-4e62-9080-1170b7af5c4a" width="500px">

```
<?php

namespace Bga\Games\SeventhSeaCityOfFiveSails\cards\_7s5s;

use Bga\Games\SeventhSeaCityOfFiveSails\cards\Scheme;

class _01044 extends Scheme
{
    public function __construct()
    {
        parent::__construct();

        $this->Name = "Armed and Marshaled";
        $this->Image = "img/cards/7s5s/044.jpg";
        $this->ExpansionName = "_7s5s";
        $this->ExpansionNumber = 1;
        $this->CardNumber = 44;

        $this->Faction = "Eisen";
        $this->Initiative = 37;
        $this->PanacheModifier = -1;

        $this->Traits = [
            "Duress", 
            "Logistics",
        ];
    }
}
```