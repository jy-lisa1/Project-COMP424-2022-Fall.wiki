Welcome to the Project-COMP424-2022-Fall wiki!

heuristics for non-leaf terminals since minimax is depth limited:
- number of walls around the opponent's position
- number of walls around our position
  - the amount of 'mobility' i.e. number of spaces you could move
- can we 'close off' the gaps between us and the opponent
- number 
- get as close to the opponent as possible and place walls around them, while trying to close any gaps if possible
  - distance to opponent: lowest number of steps until check_valid_step from our position to the opponent is true
- absolute distance (x distance + y distance) between us and the opponent


methods needed:
- possible places we can end up within max moves