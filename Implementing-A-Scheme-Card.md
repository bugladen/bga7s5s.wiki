# Implementing a Scheme Card

To implement a scheme card:
1. Create a new PHP file in the proper set directory
2. Create a class with the proper name that inherits from the existing Scheme class
3. Using the card as a reference, set the properties of the new class as illustrated below
4. Add any necessary Action classes
5. Add any necessary Reaction classes
6. Add any necessary Technique classes
7. Add any necessary Maneuver classes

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