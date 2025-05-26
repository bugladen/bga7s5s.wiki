The BGA framework is a large state machine.  Every time a user action or decision has to be made, the state machine moves to a new state.  Therefore, there will be times when implementing a new card that a new state will have to be added to the 7s5s state definition.

The overall states for 7s5s are stored in states.inc.php.  No additional states should be added to this file unless it contributes to the overall flow of the game.  States for card actions and decisions should be placed in their own file, as described below:

| Set | File |
| -- | -- |
| Core | states.7s5s.php |
| Tooth and Claw | states.tac.php |
| Fate and Fortune | states.faf.php |

### State file format

To add a new state, add an entry similar to the code below:

```
   States::HIGH_DRAMA_PLAYER_TURN_01029 => [
        "name" => "highDramaPhase01029",
        "description" => clienttranslate('${actplayer} is choosing options to perform an Action.'),
        "descriptionmyturn" => clienttranslate('The Pressure Is On: ${you} must choose a character to target:'),
        "type" => "activeplayer",
        "args" => "argsForState",
        "possibleactions" => [
            "actFromCardWithIds",
            "actFromCardPass"
        ],
        "transitions" => [
            "cardChosen" => States::HIGH_DRAMA_PLAYER_TURN_EVENTS,
        ]
    ],
```

The definitions of the above fields is described in the [BGA Studio Docs](https://en.doc.boardgamearena.com/Your_game_state_machine:_states.inc.php); however, several fields need to be noted.

