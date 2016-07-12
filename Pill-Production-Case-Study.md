The pill production case study is based on the application scenario [presented by Chaplin et al.](http://www.sciencedirect.com/science/article/pii/S2405896315006321) It models a self-organizing system designed to produced personalized medicine. By adapting dosage and composition of medicine to individual factors, negative side effects can be avoided and treatment efficiency can be improved. Self-organizing systems typically have a particularly high resilience to component failures. This resilience presents a challenge to safety analysis frameworks like S#.

The S# version of the case study can be found [here]().

## Description
The system consists of several production stations connected by conveyor belts. The production stations load empty pill containers on the conveyor belts, insert ingredients into pill containers or remove the pill containers from the system and palletize them. Recipes specify the specific personalized composition of the pills the system must produce. For each recipe, an `Observer/Controller` mechanism finds a sequence of connected stations that is capable of processing pill containers according to the recipe.

## Faults
Since the objective of the case study was to analyze the limits of the self-organization mechanism, only those faults were modeled that the self-organization mechanism can compensate (tolerable faults). For example, a station might break down completely due to power loss. In this case, the `Observer/Controller` can use a different station instead. Furthermore, there are faults that prevent a station from dispensing a certain ingredient, a fault that prevents it from dispensing any ingredient, a fault that prevents the station from loading pill containers on a conveyor belt, and a fault preventing the palletization of pill containers.

## Hazards
The hazard we are interested in is that the system's reconfiguration mechanism does not find a valid reconfiguration. This hazard occurs when too many components have failed and the system's redundancy is exhausted.
An analysis of this hazard thus quantifies the self-organization mechanism's limits.

## Challenges
The primary challenge in analyzing this case study is the high number of component faults and the vast state space. In order to conduct this analysis in an acceptable time frame, several optimization approaches were necessary.