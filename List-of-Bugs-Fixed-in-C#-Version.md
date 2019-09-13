Bug 1: Deployment Controller Y value fix
* Original Code:  > row = Convert.ToInt32(Math.Floor((mouse.Y) / (UtilityFunctions.CELL_HEIGHT + UtilityFunctions.CELL_GAP))); <
* Updated Code:  > row = Convert.ToInt32(Math.Floor((mouse.Y ***- UtilityFunctions.FIELD_TOP***) / (UtilityFunctions.CELL_HEIGHT + UtilityFunctions.CELL_GAP)));