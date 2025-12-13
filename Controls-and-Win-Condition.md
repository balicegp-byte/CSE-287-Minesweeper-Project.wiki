# Controls

## Initial Start
To begin playing, set `SW[1:0] = 2'b11`.

## Move
When `SW[2] = 1'b0`, use `KEY[3:0]` to move the cursor.

## Select and Place Flag
When `SW[2] = 1'b1`:
- `KEY[1]` reveals (selects) the current tile
- `KEY[0]` toggles a flag on the current tile

## Cheat Switches
After choosing your initial start location:
- `SW[9]` reveals mines
- `SW[8]` reveals numbers

**Note:** The numbers cheat is currently bugged; once enabled it may require a restart to disable.

## Win and lose Condition
Player will win if all safe tiles have been revealed. Player will lose if mine is selected

## Number values
Below are the values for the numbers.
- 0 → 24'hFFFFFF (white) 
- 1 → 24'h0000FF (blue) 
- 2 → 24'h008000 (green) 
- 3 → 24'hFF0000 (red) 
- 4 → 24'h000080 (dark blue / navy) 
- 5 → 24'h800000 (maroon) 
- 6 → 24'h008080 (teal) 
- 7 → 24'h000000 (black) 
- 8 → 24'h808080 (gray) 
