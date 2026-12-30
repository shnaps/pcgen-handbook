---
title: Solver variables, scopes and tables
---

# Solver variables, scopes and tables

A variable must be declared before [`MODIFY`](variables-and-formulas.md) can change it.
This page covers the declaration, the scopes, the formula language and the lookup tables.

It does not cover `DEFINE`, which belongs to the older system. See
[declaring a variable](declaring-variables.md).

## Declaring a variable

The [PCC](../files/pcc.md) names a variable file:

```
VARIABLE:sample__variables.lst
```

Each line of that file declares one variable:

```
GLOBAL:NUMBER=SampleReach	EXPLANATION:How far the character reaches.
LOCAL:PC.EQUIPMENT|NUMBER=SampleBulk	EXPLANATION:How awkward the item is to carry.
```

| Part | Is |
|---|---|
| `GLOBAL:` | one variable for the whole character |
| `LOCAL:<scope>\|` | one variable for every object in that scope |
| `NUMBER=` | the format. Leave it out and the format is `NUMBER` |
| the name | a letter, then letters, digits and underscores |
| `EXPLANATION:` | text for whoever reads the declaration later |

`GLOBAL:` or `LOCAL:` must be the first tag on the line. Shipped data has **59** `GLOBAL:`
fields and **57** `LOCAL:` fields.

Each format has a default value, which
[`DEFAULTVARIABLEVALUE`](data-controls.md#defaultvariablevalue) sets.

**What breaks:**

| You wrote | The log says |
|---|---|
| a name with a space or a hyphen | `<name> is not a valid variable name` |
| a scope that does not exist | `Could not find scope: <scope>` |
| one name in one scope with two formats | `<name> was asserted in scope: <scope> with format ...` |
| one name in two related scopes | `A Variable was asserted in incompatible variable scopes` |

The global scope and `PC.STAT` are related, so they cannot share a name. Repeating an
identical declaration is legal. Two data sets may each declare the same variable.

*Source: [`GlobalToken.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/plugin/lsttokens/variable/GlobalToken.java), [`LocalToken.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/plugin/lsttokens/variable/LocalToken.java), [`DatasetVariable.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/cdom/content/DatasetVariable.java), [`VariableManager.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/formula/code/src/java/pcgen/base/formula/inst/VariableManager.java)*

## The scope names

| Scope | Holds one value per |
|---|---|
| `PC` | character. This is the global scope |
| `PC.EQUIPMENT` | piece of equipment |
| `PC.EQUIPMENT.PART` | equipment head |
| `PC.RACE` | race |
| `PC.SAVE` | saving throw |
| `PC.SIZE` | size |
| `PC.SKILL` | skill |
| `PC.STAT` | stat |

Any other `PC.<NAME>` is a dynamic scope that a data set declared. `PC.MOVEMENT` is one.

*Source: [`pcgen/cdom/formula/scope/`](https://github.com/PCGen/pcgen/tree/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/cdom/formula/scope)*

## Dynamic scopes

A dynamic scope lets a data set invent a kind of object. It takes four files:

```text
data control file    DYNAMICSCOPE:STANCE
variable file        LOCAL:PC.STANCE|NUMBER=Poise
DYNAMIC: file        STANCE:Low
ability file         Sample Feat	CATEGORY:FEAT	GRANT:STANCE|Low	MODIFYOTHER:PC.STANCE|Low|Poise|SET|2
```

The first line creates the scope. The third creates one object in it. `GRANT:` gives that
object to the character. Shipped data has **13** `GRANT:` fields, all for `MOVEMENT`.

**What breaks.** A `DYNAMIC:` file line with an undeclared scope logs `no DYNAMICSCOPE of
this type was defined`. `GRANT:` fails on an `Ungranted` object, such as a spell.

*Source: [`DynamicScopeToken.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/plugin/lsttokens/datacontrol/DynamicScopeToken.java), [`DynamicLoader.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/rules/persistence/DynamicLoader.java), [`GrantLst.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/plugin/lsttokens/GrantLst.java)*

## Formulas

The last argument of `MODIFY` may be a formula:

```
MODIFY:SampleReach|SET|if(SampleSize>4,10,5)
MODIFY:SampleReach|SET|max(value()-5,5)|PRIORITY=10
```

| Kind | What you may write |
|---|---|
| arithmetic | `+` `-` `*` `/` `%` `^` |
| comparison | `==` `!=` `<` `>` `<=` `>=` |
| logic, on `BOOLEAN` values only | `&&` `\|\|` `!` |
| number functions | `abs` `ceil` `floor` `max` `min` `round` |
| choosing a value | `if(<test>,<then>,<else>)` |
| the value so far | `value()` |
| arrays and optional values | `length` `slice` `isEmpty` `isPresent` `getOptional` |

`value()` returns what the variable held before this modifier ran. The second line above
reads as "reduce by 5, never below 5".

Function names ignore case. PCGen adds more functions, such as `lookup` below. A data set
can add its own with [`FUNCTION:`](data-controls.md#function).

*Source: [`Operator.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/formula/code/src/java/pcgen/base/formula/parse/Operator.java), [`FormulaUtilities.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/formula/code/src/java/pcgen/base/formula/inst/FormulaUtilities.java), [`ValueFunction.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/formula/code/src/java/pcgen/base/formula/function/ValueFunction.java)*

## Tables

A formula can read a table. The PCC names the file with `DATATABLE:`, and the file is
comma-separated:

```text
STARTTABLE:Sample Load
Might,Limit
NUMBER,NUMBER
1,10
5,50
10,100
ENDTABLE:Sample Load
```

After the name come the column names, then the column formats, then the data. A line
starting with `#` is a comment.

```
MODIFY:SampleLimit|SET|lookup("Sample Load",SampleMight,"Limit","LASTLTEQ")
```

| Argument | Is |
|---|---|
| 1 | the table name |
| 2 | the value to find in the **first** column |
| 3 | the column to return |
| 4 | `"EXACT"`, the default, or `"LASTLTEQ"` |

`LASTLTEQ` picks the last row at or below the value. A might of 7 finds the row for 5.

**What breaks.** A value with no matching row returns the default for the column's format.
The log says `Lookup called on invalid item`. A column that the table does not have does
the same, with `Lookup called on invalid column`.

One column name has one format across every table. A second table that gives it another
format fails to load.

*Source: [`TableLoader.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/rules/persistence/TableLoader.java), [`LookupFunction.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/plugin/function/LookupFunction.java), [`DataTable.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/cdom/format/table/DataTable.java)*

## The global modifier file

`MODIFY` is illegal in a `.pcc`. A modifier that belongs to no object goes in a file that
the PCC names with `GLOBALMODIFIER:`.

```
MODIFY:SampleReach|SET|5
MODIFYOTHER:PC.MOVEMENT|Walk|SamplePace|SET|30
```

The file accepts `MODIFY` and `MODIFYOTHER` only, one per line. A line with a tab in it is
ignored, and the log says `Global Modifier File prohibits multiple tokens per line`.

*Source: [`GlobalModifierLoader.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/lst/GlobalModifierLoader.java)*

## Related

- [Variables and formulas](variables-and-formulas.md) — `MODIFY`, `MODIFYOTHER` and the order they run in
- [Data controls](data-controls.md) — `DEFAULTVARIABLEVALUE` and `FUNCTION`
- [The formula system](../../internals/formula-system.md) — the Java underneath
