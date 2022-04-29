# Setup
Install Python 3.6 and run `main.py`.

The result should be a plot that looks somewhat similar to this:

<img src="https://github.com/kentmc/iqtest-generator/blob/master/examples/difficulty-010.png" width="300">

By changing `difficulty = 10` in `main.py`, you can make the test easier or harder to solve.

Example of `difficulty = 1`:

<img src="https://github.com/kentmc/iqtest-generator/blob/master/examples/difficulty-001.png" width="300">

Example of `difficulty = 100`:

<img src="https://github.com/kentmc/iqtest-generator/blob/master/examples/difficulty-100.png" width="300">

Examples of puzzles with difficulties from 1 to 100 is located in `/examples`.

# How it works
Based on difficulty, it is determined how many Objects should be present, and how many Attributes that will be changing in each picture.
Greater difficulty means more Objects and more changing Attributes.

The Attributes are:
* Shape: `[SQUARE, CIRCLE, HORIZONTAL_LINE, VERTICAL_LINE]`
* Color: `[RED, GREEN, BLUE, WHITE, BLACK, YELLOW, CYAN, MAGENTA]`
* Position: `x in [1, 2, 3], y in [1, 2, 3]`

An Object starts with a random value for each Attribute, and if it is determined that some of its Attributes should be changing, a random collection of Attributes are chosen according to a randomly chosen Pattern.

The Patterns are as follows
* ShapePattern - Shuffles between 3 randomly chosen Shapes
* ColorPatter - Shuffles between 3 randomly chosen Colors
* MovePattern
  * Initially picks a random `dx` and `dy` from the list `[-2, -1, 0, 1, 2]` where both `dx` and `dy` cannot be `0`. Each iteration, Position is updated according to `dx` and `dy`.
  * Initially decides randomly if Object's Position should warp or bounce when reaching the end of the grid / a wall.


Starting of with the initial position, the next picture of the logical sequence is made by performing a single iteration, where all Objects change their Attributes according to their Patterns.
That result of the last iteration is not added to the logical sequence, since this is the solution. Instead, it is a added to a list of possible solution choices. To generate more solution choices, the solution itself is cloned, and a random Attribute is changed. It is checked that the visual representation of all solution choices differs with at least one pixel.


