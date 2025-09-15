# Retreat condition

The [**NLNM armor**](https://github.com/Past-The-War-Earth/ThoughtDialog) command and control state can be determined by two factors

## Human Factor
SUM(Physics, Tactics, Morale)

range

MIN(20, SUM(0-10, 0-10, 0-10)) = 30 to 20

## Machine Factor

MIN(95, 100 - MAX(Per_Body_Part_Hardware_Failure) * 250 - Software_Error_Rate * 250) = 100 to 95

## Combined Factor

Human Factor / 105 - Machine Factor

(30 to 20) / (5 to 10) = 6 to 2

At the beginning of a simulation the top commanders of opposing parties will agree upon the lowest acceptable NLNM command and control state in the range of 4 to 2, before the simulation begins.  The first oponent below the selected number retreats from the simulated battle.

From the very beginning (Alpha-70K) this will be built in based on two Reasoning Knots (RK) (upper and lower), per simulated participant.
