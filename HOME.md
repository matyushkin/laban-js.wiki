For a demo project we propose to create seven items, which I have listed below:

## WebPage structure

3 buttons to select the level of experience:
* Beginner. 
* Middle.
* Advanced. 

3 input forms:
* The combination of the codes (for now just a string of numbers).
* The rest time between combinations ( seconds, integer).
* The number of repetitions (integer).
And the last element – button to start training on the selected level data.

The choice of level determines input forms prefilled content (placeholders) with random numbers from the corresponding intervals (this is only for example, we define it more precisely during demo test):

* Beginner level: a combination of 3-5 of characters, rest 10-15 seconds, the number of repetitions 2-3.
* Middle level: a combination of 5-7 characters, rest 5-10 seconds, the number of repetitions 3-4.
* Advanced level: a combination of 7-10 characters, rest time 1-5, the number of repetitions 5-7.

So we need to write a function that returns the appropriate pseudorandom values depending on experience level.


## Table with codes for the combination
The numbers in the combinations string correspond to the various categories in the improvisation method proposed by Laban.

| Number | Category                  | Possible options                                           |
| ----- | -------------------------- | ------------------------------------------------------------ |
| 1     | body parts               | 28 body parts                                               |
| 2     | type of movement              | stopping, unbalancing, falling, turning, jumping, opening, free movement, squeezing, twisting, changing support |
| 3     | duration of movement | long-term, instantaneous                                         |
| 4     | quality of movement         | swing, touch, wiggle, slip, kick, whiplash |
| 5     | space             | single focus, moving focus                        |
| 6     | mode of movement | impact, impulse, continuous movement, rebound           |
| 7     | figure                     | circle, line, broken line, point, triangle, quadrangle  |

## How the program works

1. Enter the combination consisting of numbers from 1 to 7, for example `6125`.
1. Enter the interval between repetitions of the combination in seconds, for example `5`.
3. Enter the number of times the combination is repeated, for example `3`.
4. Click the button to play commands by voice.

The user can also use data that is already contained in the placeholder. Then just click the "Play" button.