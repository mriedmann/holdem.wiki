# Decisions

## General

* We do see card games as own entity not as specialization of games because it is an useless layer of abstraction in this context. We don't whant to model a general game engine. 
* We use the following abbrevations for the cards to have a all-single-characters set: A K Q J T 9 8 7 6 5 4 3 2
* We will not define a "OneAce" CardRank because such a thing does not exist in our domain. We are going to Implement the "Ace is One in Straights" mechanic inside the rating logic.
* We ignore the propper FullHouse win evaluation rule and go with a simplified one (higher ThreeOfAKind wins, same is split pod)