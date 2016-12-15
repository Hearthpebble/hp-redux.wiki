Welcome to the hp-redux wiki!

### Roadmap
1. Setup redux sever-side to handle all game related state.
2. Add react client-side application to display state and handle user input.
3. Add multiplayer with socket.io.
4. Allow multiple simultaneous games.

### Reducers
* [Auras](https://github.com/Bebersohl/hp-redux/wiki/Auras)
* [Effects](https://github.com/Bebersohl/hp-redux/wiki/Effects)
* [Game](https://github.com/Bebersohl/hp-redux/wiki/Game)
* [Players](https://github.com/Bebersohl/hp-redux/wiki/Players)
* [Deck Cards](https://github.com/Bebersohl/hp-redux/wiki/Deck-Cards)
* [Heros](https://github.com/Bebersohl/hp-redux/wiki/Heros)
* [Weapons](https://github.com/Bebersohl/hp-redux/wiki/Weapons)
* [Minions](https://github.com/Bebersohl/hp-redux/wiki/Minions)

### Actions
#### Permanent
* `SUMMON`
* `DRAW`
* `KILL`
* `HEAL`
* `FREEZE`
* `GIVE` - give target aura
* `TAKE` - remove target aura

#### Temporary
* `CHANGE_MANA`
* `CHANGE_ATTACK`
* `CHANGE_HEALTH`
* `STOLEN`
* `SPELL_DAMAGE_MULTIPLIER`
* `HEAL_POWER_MULTIPLIER`

### Events
* `CARD_PLAYED`
* `CARD_USED`
* `SPELL_CAST`
* `TURN_ENDED`
* `TURN_STARTED`
* `MINION_DIED`
* `MINION_PLACED`
* `MINION_SUMMONED`
* `AFTER_ADDED`
* `CHARACTER_HEALED`
* `CHARACTER_DAMAGED`

