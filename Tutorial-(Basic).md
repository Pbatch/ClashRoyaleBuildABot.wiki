In this tutorial we will be designing a bot that plays actions randomly.

1) Create a subclass of Bot (`src/bot/bot.py`).

```python
class RandomBot(Bot):
    pass
```

You don't have to inherit from Bot, but it is useful to do so as it has the following methods:
    
* `get_state()` - Retrieve the current state of the game.
    
* `get_actions(state)` - Calculate the playable actions for the given state.
    
* `play_action(action)` - Play the given action.

By using Bot you need to provide the following arguments:

* `card_names` - The names of the cards in your deck.

* `action_class` - The base class that each action with belong to.

By default, `action_class` is Action (`src/bot/action.py`)

```python
class Action:
    def __init__(self, index, tile_x, tile_y, name, cost, type_, target):
        self.index = index
        self.tile_x = tile_x
        self.tile_y = tile_y
        self.name = name
        self.cost = cost
        self.type = type_
        self.target = target

    def __repr__(self):
        return f'{self.name} at ({self.tile_x}, {self.tile_y})'
```

It's a simple class that stores various details about an action and has a string representation.

2) Define a run method for your bot.

Every few seconds your bot needs to do the following:

* Set the state of the game

* Retrieve a list of playable actions

* Choose an action to play

* Play the given action

```python
def run(self):
    # Reset the emulator the right position
    self.screen.reset()
    while True:
        # Set the state of the game
        self.set_state()
        # Retrieve a list of playable actions
        actions = self.get_actions()
        if actions:
            # Choose an action to play
            action = random.choice(actions)
            # Play the given action
            self.play_action(action)
        time.sleep(3)
```

3.) Load the emulator, start a game, and watch your bot play!

```python
from src.bot.random.random_bot import RandomBot

card_names = ['minions', 'archers', 'arrows', 'giant',
              'minipekka', 'fireball', 'knight', 'musketeer']
bot = RandomBot(card_names)
bot.run()
```