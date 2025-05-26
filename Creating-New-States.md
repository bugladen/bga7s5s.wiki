The BGA framework is a large state machine.  Every time a user action or decision has to be made, the state machine moves to a new state.  Therefore, there will be times when implementing a new card that a new state will have to be added to the 7s5s state definition.

The overall states for 7s5s are stored in [states.inc.php](https://github.com/bugladen/bga7s5s/blob/8b1f8c85aebaf725aa8eda5afa17782b4ec84804/states.inc.php#L4).  As the size of this file grew, I felt that set-specific states should be broken into their own files.  Therefore, no additional states should be added to states.inc.php unless it contributes to the overall generic flow of the game.  Instead, states for card actions and decisions should be placed in their own file, as described below:

| Set | File |
| -- | -- |
| Core | states.7s5s.php |
| Tooth and Claw | states.tac.php |
| Fate and Fortune | states.faf.php |

## State file format

To add a new state, add an associative array entry similar to the code below to the correct file as specified above:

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

The above item is identified in the state machine by a State ID.  This is very important and is defined below.

The fields definitions are described in the [BGA Studio Docs](https://en.doc.boardgamearena.com/Your_game_state_machine:_states.inc.php); however, several fields need to be noted:

| Field | Notes
| -- | -- |
| name | The name of the state is key in tying many elements together, included front- and back-end code, as will be noted below. |
| args | The name of the PHP function that will supply the JSON structure of arguments to the front-end. The function must be placed in a specific file, as noted in the table below. |
| possibleactions | A list of PHP function names that are executed as the result of front-end UI submission. |
| transitions | An associative array of names and states |

## State ID 

State Ids are numbers and are declared as constants in States.php.  It is imperative to add constant entry in States.php for your new state and reference it everywhere. Using a constant is descriptive and easily identifiable instead of using a number.