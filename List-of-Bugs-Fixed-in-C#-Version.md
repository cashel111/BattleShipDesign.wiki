Bug 1: Deployment Controller Y value fix
* Original Code:   row = Convert.ToInt32(Math.Floor((mouse.Y) / (UtilityFunctions.CELL_HEIGHT + UtilityFunctions.CELL_GAP))); 
* Updated Code:   row = Convert.ToInt32(Math.Floor((mouse.Y ***- UtilityFunctions.FIELD_TOP***) / (UtilityFunctions.CELL_HEIGHT + UtilityFunctions.CELL_GAP)));

Bug 2: Direction Flipping not working
* Original Code: else if (UtilityFunctions.IsMouseInRectangle(UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP, DIR_BUTTONS_WIDTH,
                TOP_BUTTONS_HEIGHT))
                _currentDirection = Direction.LeftRight;
* Updated Code: else if (UtilityFunctions.IsMouseInRectangle(UP_DOWN_BUTTON_LEFT, TOP_BUTTONS_TOP, DIR_BUTTONS_WIDTH,
                TOP_BUTTONS_HEIGHT))
                _currentDirection = Direction.***UpDown***;