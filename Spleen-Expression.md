A `spleen` filter expression is a string that can be used as input from
external sources, such as in URL query strings.

__Contents__
  * [clause](#clause-the-smallest-spleen-expression)
    + [subject](#subject)
    + [verb & object](#verb--object)
      - [compare verb](#compare-verb)
      - [range verb](#range-verb)
      - [array verb](#array-verb)
      - [search verb](#search-verb)
  * [join clauses with conjunctives](#join-clauses-with-conjunctives)
  * [group clauses with parentheses](#group-clauses-with-parentheses)
  * [using spleen expression in URL](#using-spleen-expression-in-url)

## `clause`: the smallest spleen expression
`clause` is a statement that describes a filter condition. Each statement
follows a `subject verb object` form, like this, `/foo/bar eq "baz"`.

### `subject`
`subject` is the thing you are filtering on. It's usually a reference to 
a field on the data you are filtering. For example, `/foo/bar` means
subfield `bar` of field `foo` of the object.

### `verb` & `object`
This is the operator you are using to perform the comparison.

#### compare `verb`
* `eq`: equal.
* `neq`: not equal to.
* `gt`: greater than.
* `gte`: greater than or equal to.
* `lt`: less than.
* `lte`: less than or equal to.

The `object` of a compare `verb` can be a field reference or a literal, 
which can be a string, a number, `true`, `false` or `nil`.

```sh
/foo/bar eq /foo/baz   # field reference as object
/foo/bar eq "baz"      # string literal, must be quoted with "
/foo/bar lt 123.456    # number
/foo/bar eq true       # boolean
/foo/bar neq nil       # nil
```

#### range `verb`

* `between`: is between two other values
* `nbetween`: is not between two other values

```sh
/foo/bar between 0,42
/foo/bar nbetween 123,456
```

#### array `verb`

* `in`: is in array.
* `nin`: is not in array.

The `object` of an array `verb` is an array.

```sh
/foo/bar in ["baz", 42]
/foo/bar nin ["baz", "foo"]
```

#### search `verb`

* `like`: matches a search string pattern
* `nlike`: does not match a search string pattern

The `object` of search `verb` is a match pattern, which is a set of
characters and wildcards used for matching string patterns, wildcards
include:

* `*`: match zero or more of any character. 
* `_`: match one of any character.
* `\`: escape a reserved wildcard character.

```sh
/quux like "Hello*"    # field quux must start with "Hello"
/quux like "Hel_o"     # field quux could be "Helao", "Helbo", but not "Helaao"
```

## Join `clause`s with `conjunctive`s

Multiple `clause`s can be concatenated with `conjunctive`s to create
a new spleen expression. `conjunctive`s include `and` and `or`.

```sh
/foo/bar neq "baz" and /qux gte 42
/foo/bar eq "baz" or /foo/baz eq "bar"
```

## Group `clause`s with parentheses

When we join multiple `clause`s with `conjunctive`s, we can use parentheses
to group some `clause`s to create a more powerful expression.

```sh
/foo/bar neq "baz" and (/qux gte 42 or /quux like "Hello*")
```

## Using Spleen Expression in URL

The spleen expression in URL must be [percent-encoded](https://en.wikipedia.org/wiki/Percent-encoding),
for example, `/foo eq 24` needs to be encoded to `%2Ffoo%20eq%2024` or
`/foo%20eq%2024`, otherwise the web server may not be able to get the
correct spleen expressions.

If you put the URL in a browser, like chrome, the browser will encode the
spleen expression for you automatically. However, if you are using tools
like `curl` or making requests in code, please percent-encode the spleen
expression first.

Here is an online url encode tool: https://www.urlencoder.org/. In
`javascript`, you can use [`encodeURIComponent`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)
to encode a spleen expression.