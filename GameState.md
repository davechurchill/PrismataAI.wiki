# How the GameState Class Works

The main class in the Prismata AI Engine is the GameState class, which handles all of the game logic and storage of Card data. I have not yet written a full tutorial for this class, but you can see plenty of sample code in the project. Here are some examples from the current system's AI player functions:

### Issuing Actions to Units
* [Iterating through GameState legal actions and issuing random actions](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/Player_Random.cpp)
* [Iterating over GameState and activating all units](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionAbility_Default.cpp)
* [Activating only Drones](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionAbility_EconomyDefault.cpp)
* [Activating all Attacking units](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionAbility_AttackDefault.cpp)
* [Activating everything except Attacking units](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionAbility_DontAttack.cpp)
* [Sniping the highest priced enemy units](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionAbility_SnipeGreedyKnapsack.cpp)
* [Chilling enemy units using a greedy knapsack solver](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionAbility_ChillGreedyKnapsack.cpp)
* [Untapping units to avoid getting breached](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionAbility_UntapAvoidBreach.cpp)

### Buying Units
* [Buy whatever we can in the order we iterate through](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionBuy_Default.cpp)
* [Buy random cards until we can't afford any more](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionBuy_Random.cpp)
* [Buy cards using the AI config opening book](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_ActionBuy_OpeningBook.cpp)

### Defending Incoming Damage
* [Defend with units in iterator order](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_Defense_Default.cpp)
* [Defend with random units](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_Defense_Random.cpp)
* [Defend to minimize purchase cost loss (greedy knapsack solver)](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_Defense_GreedyKnapsack.cpp)
* [Defend to minimize purchase cost loss (all permutations solver)](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_Defense_Solver.cpp)


### Breaching Enemy Units
* [Breach units in iterator order](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_Breach_Default.cpp)
* [Breach units in random order](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_Breach_Random.cpp)
* [Breach units to maximuze cost loss (greedy knapsack solver)](https://github.com/davechurchill/PrismataAI/blob/master/source/ai/PartialPlayer_Breach_GreedyKnapsack.cpp)