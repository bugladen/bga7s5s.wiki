Actions are handled as separate classes attached to Cards.  To implement an Action, first choose what type of action you are going to create.  This affects what Action class you are going to be inheriting from.  The inherited classes included useful and essential functionality.

### Types of Action Classes

| Inherited Class | Reasoning |
| -- | -- |
| AttachmentAction | Use for Actions on Attachments. |
| CardAction | Use for general Actions. |
| CharacterAction | Use for Actions on Characters who are self-performing. |
| EventCityAction | Use for Actions attached to City Event Cards. |
| RiskAction | Use for Actions attached to Risk cards that are played from hand. |
| RiskCityAction | Use for Actions attached to Risk cards that are played from hand, but require a Performer in the City. |
| SchemeAction | Use for Actions attached to Scheme cards. |
| SchemeCityAction | Use for Actions attached to Scheme cards but require a Performer in the City. |

### Create Class File

Create a file called `Action_XXXXX.php`, where X is the card number.  Place this file in the correct [Action folder](https://github.com/bugladen/bga7s5s/wiki/Folder-Structure#action-class-locations).  Create a skeleton class like the one described below.

```
class Action_01180 extends CharacterAction
{
    public function __construct()
    {
        parent::__construct();

        $this->Name = "Equip Artifact from City Deck";
    }
}
```

Set the `Name` property of the class to a short but descriptive phrase.  `Name` is what will be displayed on the title bar of the UI as a button, along with all other actions that are available.
![image](https://github.com/user-attachments/assets/a1dcdd71-b034-4c00-9437-0a6bbfabf525)



## Implement isAvailableToPlayer() Method

This method is called by the framework and will determine if the action will be show on the interface as an available action.  Always call the parent method and return if the result is false.

Add code to check for specific conditions.  For example, this checks to see if Kaj is in the city.
```
public function isAvailableToPlayer(int $playerId, Theah $theah): bool
{
   if ( ! parent::isAvailableToPlayer($playerId, $theah))
   {
      return false;
   }

   $kaj = $this->getOwningCard($theah);

   return $theah->cardInCity($kaj);
}
```

You must implement the ISorcererAbility interface if the Action has the Keyword "Sorcerer" as part of its declaration on the card.

You must publish an ActionResolved event at the logical end of your action.  Several characters (like Soline el Gato) react off of Actions.