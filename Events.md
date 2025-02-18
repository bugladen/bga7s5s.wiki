Events are used to allow cards in play and other mechanisms to contribute to the state of the game.
Events are queued to the database and run when Theah::runEvents() is called.

Events can be given priority values.  During Theah::runEvents(), events are pulled from the database until the events table is empty.  The event with highest priority is pulled, then order of queueing is pulled.

### EventTransition

A transition event is used when, during an event, a card needs to interrupt the state of the game to give a user a choice.  Transition events are usually queued with a higher priority to allow the transition to interrupt any waiting events.