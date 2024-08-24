The height of the wage is important for difficulty.

# Configuration options
Allow separate configurations for slaves, children, grown colonists.

There are modded playthroughs with alien races or certrain "worker ideoligions". Those playthroughs should be supported through "manual configuration per pawn".

"Class configs" for slaves, children and colonists. Can be global settings?
Manual overrides per individual pawns possible. Manual overides must be stored within the game component to be save specific.


# Static Wages
Static wages are easy to understand and configure. Every pawn wants the same wage indescriminate of anything

#Growing wages
Scaling the wages based on game state. 

Initial trials showed that calculating wages based on skills feels off. Instead, calculatign the wage based on colony wealth and colonist expectations might proove better?

What should be considered calculating the wage expectation?
* strength of the pawn = max skills or pawn wealth
* wealth of the colony = colony wealth?
* game stage = expectations of pawn or colony wealth?

colony wealth: problematic, as a multi-colony playthrough makes it complicated to map a pawn to a colony

wealthier pawns (with high skills and strong equipment) usually are a guarantee for a wealthy colony. Only using the pawn worth and not the colony wealth might be sufficient.

average_wage = pawn_expectation_factor * pawn_wealth  * fixed_difficulty_scale

e.g. average_wage = 1.0 sky_high_expectations * 50.000 pawn_wealth * 0.01 fixed_difficulty_scale

problem: pawns wearing expensive stuff want higher wages.

alternative: average_wage = pawn_skills * pawn_expectation_factor * fixed_difficulty_scale?

