# NBA Shot Probability

I built a model that estimates the chance an NBA shot goes in, using
where it was taken, the type of shot and the game clock.

It studied the 2023-24 regular season and was tested on 2024-25.

| Approach | Log loss (lower is better) |
|---|---|
| Guess the average every time | 0.691 |
| My model | 0.637 |

## Expected points by location
![Expected points](expected_points.png)

The rim is the most valuable spot, then the corner three.
Long twos are among the worst trades.

## Make chance by location
![Make chance](make_chance.png)

## Limits
No defender tracking, and free throws are not counted.

## Credits
Data: [shufinskiy/nba_data](https://github.com/shufinskiy/nba_data).
I used AI to help write the code, then worked through running and
reading it step by step.
