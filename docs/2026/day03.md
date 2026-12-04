{%
aoc.day = 3
%}

# Day 3: Foggy Forest

@:include(/inc/solutionHeader.md)

## Solution Summary

1. Parse input into a grid
2. Count number of squares

## Part 1

I'm using the Grid from my common library for this.

```scala 3
def parse(str: String): Grid[Boolean] = Grid.fromString(str.trim)(_ == '#')
```

Counting the number of squares sucks a LITTLE, but its not too bad. I guess.
I test the upper left corner to see how many valid squares it's a part of.
```scala 3
def testForSquares(grid: Grid[Boolean], at: Vec2[Int]): Int =
  if !grid(at) then 0
  else if at.x + 1 == grid.width || at.y + 1 == grid.height then 0
  else
    // Find all points along the current x line with a point
    val distances = (at.x + 1 until grid.width).filter(x => grid(x, at.y)).map(_ - at.x)
    distances.count: distance =>
      // then count the amount of THOSE points that have matching square corners
      // (all same distance)
      grid.getOrElse(at.x, at.y + distance, false)
      && grid.getOrElse(at.x + distance, at.y + distance, false)
```

Then using mapN to get every single point in a grid, test every point!
```scala 3
def part1(input: Grid[Boolean]): Int =
  // mapN, not parMapN
  ((0 until input.width).toList, (0 until input.height).toList)
    .mapN((x, y) => testForSquares(input, Vec2(x, y))).sum
```


## Part 2

I cannot express the amount of pain I felt reading part 2. Well, I can. This next paragraph is dedicated to exactly that.

fgeoi;sdgvhidsoigj WHAYY YHY Oooh WWHYYYYY WHYYY WHYY iojgdskifdsihkf

As you can imagine the above approach REALLY SUCKS! LIKE! It's SPECIFICALLY HARDCODED to only work with a grid aligned square!

We have to throw the entire thing away.

Let's start from scratch - we still only want to have ONE corner succeed at the check, so we need to limit _what_ rotations we'll
be testing. I test all rotation slopes pointing down and to the right (also including the horizontal line to the right).

The distance filtering above doesn't really work (I'm sure if you tried you could get it to work but I didn't bother).

Enough beating around the bush, here's the part 2 test for squares function:

```scala 3
def testForSquaresP2(grid: Grid[Boolean],
                    at: Vec2[Int],
                    validRotations: List[Vec2[Int]]): Int =
  def testRotation(v: Vec2[Int]): Boolean =
    // first corner clockwise from start
    grid.getOrElse(at + v, false)
    // first corner counterclockwise from start
    && grid.getOrElse(at.x - v.y, at.y + v.x, false)
    // corner opposite start
    && grid.getOrElse(at.x - v.y + v.x, at.y + v.y + v.x, false)
  if !grid(at) then 0
  else validRotations.count(testRotation)
```

`validRotations` is a BIT of a misnomer, but I couldn't think of a better name for it. It contains all possible rise/run values for the current
grid size.

It's calculated as such:
```scala 3
val validRotations =
  // mapN, not parMapN!
  (
    (1 until input.width).toList,
    (0 until input.height).toList
  ).mapN(Vec2.apply)
```

Note how the x value starts at 1 and y starts at 0. We don't want to allow straight vertical lines otherwise we would allow grid-aligned squares
to start at their top right corner.

Part 2 from there is simple.
```scala 3
def part2(input: Grid[Boolean]): Int =
  val validRotations =
    (
      (1 until input.width).toList,
      (0 until input.height).toList
    ).mapN(Vec2.apply)
  ((0 until input.width).toList, (0 until input.height).toList)
    .mapN((x, y) => testForSquaresP2(input, Vec2(x, y), validRotations)).sum
```


## Final Code

```scala 3
def parse(str: String): Grid[Boolean] = Grid.fromString(str.trim)(_ == '#')

def testForSquares(grid: Grid[Boolean], at: Vec2[Int]): Int =
  if !grid(at) then 0
  else if at.x + 1 == grid.width || at.y + 1 == grid.height then 0
  else
    val distances = (at.x + 1 until grid.width).filter(x => grid(x, at.y)).map(_ - at.x)
    distances.count: distance =>
      grid.getOrElse(at.x, at.y + distance, false)
      && grid.getOrElse(at.x + distance, at.y + distance, false)

def part1(input: Grid[Boolean]): Int =
  ((0 until input.width).toList, (0 until input.height).toList)
    .mapN((x, y) => testForSquares(input, Vec2(x, y))).sum

def testForSquaresP2(grid: Grid[Boolean],
                    at: Vec2[Int],
                    validRotations: List[Vec2[Int]]): Int =
  def testRotation(v: Vec2[Int]): Boolean =
    // first corner clockwise from start
    grid.getOrElse(at + v, false)
    // first corner counterclockwise from start
    && grid.getOrElse(at.x - v.y, at.y + v.x, false)
    // corner opposite start
    && grid.getOrElse(at.x - v.y + v.x, at.y + v.y + v.x, false)
  if !grid(at) then 0
  else validRotations.count(testRotation)

def part2(input: Grid[Boolean]): Int =
  val validRotations =
    (
      (1 until input.width).toList,
      (0 until input.height).toList
    ).mapN(Vec2.apply)
  ((0 until input.width).toList, (0 until input.height).toList)
    .mapN((x, y) => testForSquaresP2(input, Vec2(x, y), validRotations)).sum
```