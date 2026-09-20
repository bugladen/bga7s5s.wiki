# Implementing an Attachment Card

Attachments come in two base classes. Pick the right guide from the stub you were given.

| Stub says… | Guide |
|---|---|
| `extends FactionAttachment` | **[[Creating a FactionAttachment|Implementing a FactionAttachment Card]]** — beginner walkthrough (equip from faction deck / hand) |
| `extends CityAttachment` | City-attachment skill / this stub's City example below — city-deck gear (full beginner guide not yet published) |

## Quick CityAttachment reminder

City-deck attachments use `CityCardNumber`, live in the city deck, and extend `CityAttachment`. Do **not** use the FactionAttachment guide for those.

Example skeleton (Eager Blade — effects still to be filled):

```php
<?php
namespace Bga\Games\SeventhSeaCityOfFiveSails\cards\_7s5s;

use Bga\Games\SeventhSeaCityOfFiveSails\cards\CityAttachment;

class _01195 extends CityAttachment
{
    public function __construct()
    {
        parent::__construct();

        $this->Name = clienttranslate('Eager Blade');
        $this->Image = '01195.jpg';
        $this->ExpansionName = '_7s5s';
        $this->ExpansionNumber = 1;
        $this->CardNumber = 0;
        $this->CityCardNumber = 19;
        $this->WealthCost = 1;

        $this->ResolveModifier = 0;
        $this->CombatModifier = 1;
        $this->FinesseModifier = 0;
        $this->InfluenceModifier = 0;

        $this->Riposte = 0;
        $this->Parry = 0;
        $this->Thrust = 0;

        $this->Traits = [
            clienttranslate('Corruption'),
            clienttranslate('Weapon'),
            clienttranslate('Melee'),
            clienttranslate('Sword'),
            clienttranslate('Unique'),
        ];
    }
}
```

For **faction-deck** Weapons / Attire / Hats / Talismans, go here:

→ [[Implementing a FactionAttachment Card]]
