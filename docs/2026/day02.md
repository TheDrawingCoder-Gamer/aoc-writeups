{%
aoc.day = 2
%}

# Day 2: Fulminating Farmland

@:include(/inc/solutionHeader.md)

## Solution Summary

There isn't really a good _summary_ that isn't just repeating the solution text.

## Part 1

My project has parsing boilerplate, but since we don't actually do any parsing we can just dummy it out:
```scala 3
def parse(str: String): String = str.trim
```

Trim is used because AOC inputs end with newlines that we don't want.

We need to know how the nodes are ordered, so at top level let's keep track of that:
```scala 3
val cycle = "roygbv"
```

To know how far the distance between two colors is, we need to get the eucledian remainder of the difference
of the indices in the cycle. So, for r to v, that's 5 - 0 rem 6 == 5. We need to also remember to check
for equality and make that 6.

Eucledian remainder is NOT in the stdlib by default! Here's my implementation:
```scala 3
extension (self: Int)
  infix def rem(that: Int): Int =
    val mod = self % that
    if mod < 0 then mod + math.abs(that) else mod
```

Ok, now counting the distance should be rather easy.
```scala 3
def part1(input: String): Int =
  input.foldLeft(('r', 0)):
    case ((cur, distance), target) =>
      val curIdx = cycle.indexOf(cur)
      val nextIdx = cycle.indexOf(target)
      val movement = 
        if curIdx == nextIdx
        then cycle.length
        else (curIdx - curIdx) rem cycle.length
      (target, distance + movement)
  ._2
```

## Part 2

Fair warning, there are better ways to do this but IN MY DEFENSE, it was 30 past midnight.

I reused the `count` function from yesterday (but unspecialized)
```scala 3
def count[A](ls: Seq[A]): Map[A, Int] =
  ls.groupMapReduce(identity)(_ => 1)(_ + _)
```

What I did was count the number of inputs, and, while the frequency map still has values in it, remove 1 from the value
with the greatest distance from the current (removing the key if it ends up being 0) and then keep track of the distance.

Here's the function for updating the Map:
```scala 3
def useItem(freq: Map[Char, Int], c: Char): Map[Char, Int] =
  freq.updatedWith(c):
    case Some(v) => Option.when(v > 1)(v - 1)
    case None => !!! // shouldnt happen
```

Then here's part 2:
```scala 3
def part2(input: String): Int =
  val freq = count(input)
  Iterator.iterate((freq, 'r', 0)):
    case (freq, cur, distance) =>
      val idx = cycle.indexOf(cur)
      val (nextTarget, added) =
        (0 until cycle.length)
          // returns a seq of (Char, Int) where Int is the distance it will take,
          // and it's in descending order already
          .map(it => (cycle((idx - it) rem cycle.length), cycle.length - it))
          // then, get the first (one that moves the most)
          // that still has a value in the freq map
          .find: (c, _) =>
            freq.contains(c)
          .get
      (useItem(freq, nextTarget), nextTarget, distance + added)
  .dropWhile(_._1.nonEmpty).next()._3
```

More or less, what I'm doing is finding the character that would move us the most for each point that we still have available.

There are better, smarter ways to do this but this does give a correct solution so eh. (Be thankful I didn't pull out `ForeverIterator`!)

## Final Code

```scala 3
import gay.menkissing.common.rem
// + other imports

def parse(str: String): String = str.trim

val cycle = "roygbv"

def part1(input: String): Int =
  input.foldLeft(('r', 0)):
    case ((cur, distance), target) =>
      val curIdx = cycle.indexOf(cur)
      val nextIdx = cycle.indexOf(target)
      val movement = 
        if curIdx == nextIdx
        then cycle.length
        else (curIdx - curIdx) rem cycle.length
      (target, distance + movement)
  ._2

def count[A](ls: Seq[A]): Map[A, Int] =
  ls.groupMapReduce(identity)(_ => 1)(_ + _)

def useItem(freq: Map[Char, Int], c: Char): Map[Char, Int] =
  freq.updatedWith(c):
    case Some(v) => Option.when(v > 1)(v - 1)
    case None => !!!

def part2(input: String): Int =
  val freq = count(input)
  Iterator.iterate((freq, 'r', 0)):
    case (freq, cur, distance) =>
      val idx = cycle.indexOf(cur)
      val (nextTarget, added) =
        (0 until cycle.length)
          .map(it => (cycle((idx - it) rem cycle.length), cycle.length - it))
          .find: (c, _) =>
            freq.contains(c)
          .get
      (useItem(freq, nextTarget), nextTarget, distance + added)
  .dropWhile(_._1.nonEmpty).next()._3
```