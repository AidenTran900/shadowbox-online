# Shadowboxing Game Spec

Two players face each other over webcam. One attacks, one defends. Roles swap on a successful dodge. First to 5 hits wins.
## TURN STRUCTURE
Each turn has two phases: Ready and Live.
Ready lasts 1 second. Both players return to neutral position. No inputs accepted.
Live begins immediately after. The attacker has 5 seconds to throw an attack. They can go at any moment. If they don't throw within 5 seconds their turn passes with no score and roles swap.

## ATTACK
The attacker points or waves their arm in one of four directions: Left, Right, Up, Down. The moment the gesture is detected it is sent to the server and broadcast to the defender immediately. No delay, no wind-up.

## DEFENSE
The defender watches the attacker and reacts by moving their head in one of four directions: Left, Right, Up, Down. The defender has 400ms from the moment their screen receives the attack to register a head movement. If they don't move within 400ms they are counted as hit.

## RESOLUTION
If the attack direction and defense direction match, the attack lands. Attacker scores a point and keeps their turn.
If the directions differ, the defender dodges. Defender scores a point and roles swap.
If the defender doesn't move in time, the attack lands. Attacker scores and keeps their turn.
If the attacker doesn't throw within 5 seconds, no score is awarded and roles swap.

## WIN CONDITION
First player to 5 points wins the match.

## LATENCY HANDLING
The 400ms defense window is measured from when the defender's client receives the attack packet, not from when the attacker threw it. This compensates for network delay server-side without adding any artificial visual delay. Players in the same region will have the fairest experience. High latency connections will feel harder to defend on, which is an accepted tradeoff.

## OUT OF SCOPE FOR NOW
Feints, stamina, combos, health bars, AI opponents, ranked mode.
