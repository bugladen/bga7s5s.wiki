You must implement the ISorcererAbility interface if an ability has the Keyword "Sorcerer" as part of its declaration on the card.

If the ability targets cards you must implement the IAbilityThatTargetsCards interface.

Also, if the ability targets characters specifically you must also implement the IAbilityThatTargetsCharacters interface.

At the beginning of the ability, you must queue the EventSorcererAbilityStart event (for cards like Hexenjagd to catch and cancel).

At the end of the ability, you must queue the EventSorcererAbilityPlayed event (for cards like Cesca and Eline)

## Make it Cancelable
You must structure the ability to be cancelable _after costs are paid_. 

Look at Sibella's action on how to implement a cancelable Sorcerer Action that uses only easily cancelable events.

Look at Pull the Strand or Boon on how to structure a cancelable Sorcerer Action that is more complex, so must use state transitions that can be canceled.