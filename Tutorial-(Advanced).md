In this tutorial we will be designing a bot that plays the standard deck (minions, archers, arrows, giant, minipekka, fireball, knight and musketeer).

Our plan is as follows:
* Design a score function for each of our units
* At each time step
    * Score all possible actions
    * Play the action with the highest score

1. Create subclasses of Bot (`src/bot/bot.py`) and Action (`src/bot/action/py`).
```python
class StandardBot(Bot):
    pass
```

```python
class StandardAction(Action):
   pass
```

2. In the StandardAction class, design a score function for each unit. I.e.
```python
def _calculate_minipekka_score(self, state):
    """
    Place minipekka on the bridge as high up as possible
    Try to target the lowest hp tower
    """
    left_hp, right_hp = [state['numbers'][f'{direction}_enemy_princess_hp']['number']
                         for direction in ['left', 'right']]
    score = [0]
    if self.tile_x == 3:
        score = [1, self.tile_y, left_hp != -1, left_hp <= right_hp]
    elif self.tile_x == 14:
        score = [1, self.tile_y, right_hp != -1, right_hp <= left_hp]
    return score
```

It is useful to use the state to score an action. In the example above,
we use the HP of the enemy towers to decide which side to put minipekka on.

We use the tile map to work out that `3` and `14` are the x-coordinates of the bridges.

![tile-map](https://user-images.githubusercontent.com/37177749/170822401-076fc4ec-93f0-441b-ac7b-3d7b875f683f.png)

