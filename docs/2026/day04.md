{%
aoc.day = 4
%}

# Day 4: Perilous Pier

@:include(/inc/solutionHeader.md)

## Solution Summary

1. Find the shortest prefix that can be repeated to make the whole barcode.

## Part 1

Ok, let's start with parsing. We're going to be working with strings so we just need to split the lines:
```scala 3
def parse(str: String): List[String] = str.trim.linesIterator.toList
```

Ok, here's the harder part - Given a prefix length, we need to see if that is a viable length to match the rest of the string.
Note we have to be careful - for the barcode `?rv`, we can't just check a prefix length of 1 naively, because `?` _matches_
`r` AND `v` - we need to basically mark a wildcard as "used" as we go along.

This sounds like a perfect use of fold left.

We want to encode the marked wildcards _and_ if we ended up not matching, so we'll use `Option[String]`

Here's the function that will be used in our fold left:
```scala 3
def combineEq(prefix: String, part: String): Option[String] =
  val r =
    // NOTE: zip will return a list AS LONG AS the SHORTEST, but that's
    // desirable here! (any overflow will be cutoff)
    prefix.zip(part).map:
      case (l, '?') => l
      // this is important! if the next segment _isn't_
      // a wildcard and we are, change to that
      // so that future segments can't use that wildcard incorrectly
      case ('?', r) => r
      // the big check: if we mismatch here then this is an invalid prefix
      case (l, r) => if l == r then l else 'X'
    // returns an IndexedSeq[Char], so we fix it up
    .mkString("")
  Option.when(!r.contains('X'))(r)
```

This is probably unoptimized (there are almost certainly ways to make this faster by short circuiting) but it was quite fast for me so
eh.

Let's do our line test function now:
```scala 3
def minLine(line: String): Int =
  // trivial case: if completely unknown use an arbitrary character
  if line.forall(_ == '?') then 1
  else
    (1 to line.length).find: len =>
      // split the line into segments of length
      val iter = line.grouped(len)
      // We'll use the first group as our prefix
      val first = iter.next()
      // Check every segment matches against the prefix
      // - if the prefix has wildcard spots that would be used by
      // this next segment, fill them in
      iter.foldLeft(Option(first)):
        case (Some(v), item) => combineEq(v, item)
        case (None, _)       => None
      .isDefined
    .getOrElse(line.length)
```

Ok, with that it's done. Part 1 is really easy from here:
```scala 3
def part1(input: List[String]): Int =
  input.map(minLine).sum
```

## Part 2

I THOUGHT Part 2 might end up running into performance constraints, but it still is really fast on my computer even when dealing
with the humongous barcode.

Here's Part 2:
```scala 3
def part2(input: List[String]): Int =
  minLine(input.mkString(""))
```

## Final Code

```scala 3
def parse(str: String): List[String] = str.trim.linesIterator.toList

def combineEq(prefix: String, part: String): Option[String] =
  val r =
    prefix.zip(part).map:
      case (l, '?') => l
      case ('?', r) => r
      case (l, r) => if l == r then l else 'X'
    .mkString("")
  Option.when(!r.contains('X'))(r)

def minLine(line: String): Int =
  if line.forall(_ == '?') then 1
  else
    (1 to line.length).find: len =>
      val iter = line.grouped(len)
      val first = iter.next()
      iter.foldLeft(Option(first)):
        case (Some(v), item) => combineEq(v, item)
        case (None, _)       => None
      .isDefined
    .getOrElse(line.length)

def part1(input: List[String]): Int =
  input.map(minLine).sum

def part2(input: List[String]): Int =
  minLine(input.mkString(""))
```