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

