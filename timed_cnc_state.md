# Retreat condition

The [**NLNM armor**](https://github.com/Past-The-War-Earth/ThoughtDialog) command and control state can be determined by two factors

## Human Factor
SUM(Physics, Tactics, Morale)

range

SUM(0-10, 0-10, 0-10) = 30 to 0

## Machine Factor

MAX(10, MIN(1, Per_Body_Part_Hardware_Failure * 100 - Software_Error_Rate * 100) / 20) = 10 to 0

## Combined Factor

Human Factor / Machine Factor

(30 to 0) / (1 to 10) = 30 to 0

Example values

30 / 5 = 6

25 / 5 = 5

20 / 5 = 4

30 / 10 = 3

20 / 10 = 2

At the beginning of a simulation the top commanders of opposing parties will agree upon the lowest acceptable NLNM command and control state in the range of 4 to 2 in half-point increments, before the simulation begins.  The first opponent below the selected number retreats from the simulated battle.

From the very beginning (version 1.1) this will be built in based on two Reasoning Knots (RK) (upper and lower), per simulated participant.  These will be the sources of sensor events that will determine Private Health as well as the state of Hardware.  The Software error rate will be determined based on Health Reduction outcomes that the software missed (starting with [version 1.2](https://github.com/Past-The-War-Earth/NLNM-combat-simulation/issues/1)).
