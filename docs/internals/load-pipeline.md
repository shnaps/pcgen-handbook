---
title: Load pipeline
---

# Load pipeline

The path from a `.pcc` on disk to a populated object graph, with the class at each
step. For the version without Java in it, see
[how loading works](../start/how-loading-works.md).

All paths are relative to the PCGen repository root, at commit
[`0e01fe87`](https://github.com/PCGen/pcgen/tree/0e01fe87e245654bda826cc94550a8a6b5149b39).

## Overview

```mermaid
flowchart TD
    A["CampaignFileLoader<br/><i>walks data/ for *.pcc</i>"] --> B["CampaignLoader<br/><i>parses each PCC line</i>"]
    B --> C["campaign tokens<br/><i>file ref -&gt; ListKey</i>"]
    C --> D["SourceFileLoader<br/><i>one loader per ListKey</i>"]
    D --> E["LstObjectFileLoader<br/><i>line -&gt; object</i>"]
    E --> F["TokenSupport<br/><i>dispatch TAG:value</i>"]
    F --> G["DeferredToken<br/><i>post-load work</i>"]
    G --> H["reference resolution"]
    H --> I["PostValidationToken<br/>PostDeferredToken"]
```

## 1. Discovery

[`CampaignFileLoader`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/CampaignFileLoader.java)
is a `PCGenTask` that walks the configured data directories for `*.pcc`. Every file it
finds is parsed into a `Campaign` and becomes a source-selection entry.

Discovery is separate from loading. A campaign appears in the list because its `.pcc`
parsed, not because its data is valid.

## 2. Parsing the PCC

[`CampaignLoader`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/lst/CampaignLoader.java)
extends `LstLineFileLoader` and handles one PCC line at a time. Each line is a tag,
dispatched to a class in
[`plugin/lsttokens/campaign/`](https://github.com/PCGen/pcgen/tree/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/plugin/lsttokens/campaign)
— 56 of them.

File-reference tags mostly extend `AbstractBasicCampaignToken`, which turns the value
into a `CampaignSourceEntry` and files it on the `Campaign` under a `ListKey`. The
whole of the PCC `SKILL:` tag is that mapping:

```java
public String getTokenName() { return "SKILL"; }
protected ListKey<CampaignSourceEntry> getListKey() { return ListKey.FILE_SKILL; }
```

*Source: [`campaign/SkillToken.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/plugin/lsttokens/campaign/SkillToken.java)*

So `SKILL:my_skills.lst` means "add this path to `FILE_SKILL`". `RACE:` maps to
`FILE_RACE`, `CLASS:` to `FILE_CLASS`, and so on. The PCC is a routing table.

`CampaignSourceEntry` resolves the path. `*/` tries the homebrew directory, then the
vendor directory, then the data directory, while `@` goes straight to the data
directory. It also handles the optional `|PRExxx` suffix that conditionally includes a
file.

`PCC:` pulls in another campaign; `CampaignLoader.initRecursivePccFiles` flattens
sub-campaign file lists into the parent.

## 3. Dispatching to loaders

[`SourceFileLoader`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/SourceFileLoader.java)
collects the file lists from every selected campaign and runs one loader per `ListKey`:

| ListKey | Loader |
|---|---|
| `FILE_RACE` | `GenericLoader<>(Race.class)` |
| `FILE_SKILL` | `GenericLocalVariableLoader<>(Skill.class, "PC.SKILL")` |
| `FILE_CLASS` | `PCClassLoader()` |

Most types need no special handling, so `GenericLoader` covers them by reflection.
Classes, abilities, kits and companion mods have their own loaders.

## 4. Line to object

[`LstObjectFileLoader`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/lst/LstObjectFileLoader.java)
reads each file and processes it a line at a time. It also implements `.MOD`, `.COPY`
and `.FORGET`, and honours a file's `(INCLUDE:` or `(EXCLUDE:` suffix. `LSTEXCLUDE` is applied a stage earlier, by `SourceFileLoader.stripLstExcludes`, which drops those files before any object loader sees them.

Reading is done by
[`LstFileLoader`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/lst/LstFileLoader.java),
a static utility. Two constants there define the file format:

```java
public static final char LINE_COMMENT_CHAR = '#';
public static final String LINE_SEPARATOR_REGEXP = "(\r\n?|\n)";
```

Field 0 becomes the object name. Every later tab-separated field is a `TAG:value`.

## 5. Token dispatch

`TokenSupport` resolves `(object class, tag name)` to a token and calls it. Lookup walks
the target object's class hierarchy, which is how a tag declared on `CDOMObject` works on
everything while one declared on `Skill` does not.

[The token system](token-system.md) owns everything else about that step: the `CDOMToken`
contract, writing through `LoadContext`, `unparse` and the round trip, and sub-tokens.
Only the dispatch's position in this sequence belongs here.

*Source: [`TokenSupport.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/rules/persistence/TokenSupport.java)*

## 6. Post-load phases

Names cannot be resolved during loading, because the target may not exist yet. So
loading finishes first. `SourceFileLoader.finishLoad` then runs nine steps in order:

1. Build `*LANGBONUS`, an internal ability.
2. `buildDeferredObjects`.
3. `buildDerivedObjects` — one skill list and one spell list per class, and one spell list
   per domain. They wait until now because `KEY:` can change the owner's key.
4. `DeferredToken.process` — per-token work needing the whole file set.
5. `validate` — duplicate keys and prohibited characters.
6. `resolveReferences` — every `CDOMReference` gets its target. Unresolved names are
   reported here.
7. `PostValidationToken`, ordered by `getPriority()`.
8. `PostDeferredToken`, ordered the same way.
9. `validateDefaults` — the default value of each variable format.

**One bad weapon aborts the load.** After `finishLoad`, `verifyWeaponsMeleeOrRanged` throws on
a weapon that is neither melee nor ranged. The dialog says `Failed to load
campaigns, see log for details`. The log names the weapon.

*Source: [`SourceFileLoader.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/SourceFileLoader.java)*

This is why an error can name a file you did not edit: the dangling reference is
detected by whatever pointed at your object.

## Where tokens come from

Token classes are not registered anywhere. They are jarred per package and claimed at
startup, which [plugin loading](plugin-loading.md) covers in full.

What matters here is the size of each family. The first two rows share a directory tree
and nothing else — they are separate registries with separate contracts, which
[adding a tag](adding-a-tag.md#three-contracts) sets out.

| Package | Classes | Provides |
|---|---|---|
| `plugin/lsttokens`, less `gamemode` | 496 | data tags, through `TokenLibrary` |
| `plugin/lsttokens/gamemode` | 157 | game mode tags, through `TokenStore` |
| `plugin/pretokens` | 215 | `PRExxx`, split into parser, test and writer |
| `plugin/bonustokens` | 55 | `BONUS:` subtypes |
| `plugin/primitive` | 23 | chooser primitives |
| `plugin/qualifier` | 22 | chooser qualifiers |
| `plugin/modifier` | 14 | formula system operators |

Counts read from the source at the pinned commit.

## What bites when you change the loader

Six things the mechanics above do not imply.

### `ParseResult.Fail` means "not my syntax", not "stop"

`TokenSupport` holds a **list** of tokens per name and tries each in turn, returning on
the first that passes. Commit and rollback happen one level up, once per tag, after that
whole loop:

```java
boolean successful = context.processToken(po, key, value);
if (successful) { context.commit(); } else { context.rollback(); }
```

So a token can write to the `LoadContext` and then return `Fail`. If a later token for
that name passes, the failed token's writes are committed with it, and nothing reports
the fault. Validate before you write.

*Source: [`TokenSupport.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/rules/persistence/TokenSupport.java), [`LstUtils.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/lst/LstUtils.java)*

### A new `.lst` file type is four edits

| Edit | In |
|---|---|
| a `ListKey<CampaignSourceEntry>` | `ListKey.java` |
| a campaign token returning it | `plugin/lsttokens/campaign/` |
| an entry in `OBJECT_FILE_LISTKEY` | `CampaignLoader.java` |
| a `loadLstFiles` call | `SourceFileLoader.java` |

Skip the third and the `.pcc` still parses. `initRecursivePccFiles` walks that list to
copy a sub-campaign's files up to the base campaign, so files declared in an included
campaign are never loaded. Nothing reports it.

*Source: [`CampaignLoader.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/lst/CampaignLoader.java)*

### Load order is a hardcoded call sequence

`SourceFileLoader` calls the loaders in a fixed order, with the dependencies written as
comments: skills before classes, domains before classes, languages before races. Move a
call and references resolve against a different object rather than failing.

### `.MOD` runs after every file, with completion switched off

`processCopies`, then `processMods`, then `processForgets`, each after the whole list of
files has been read. `processComplete` is set to `false` before the `.MOD` pass, and
`completeObject` returns immediately while it is false. An object that a `.MOD` line
creates is never stored.

Detection is a substring test, `firstToken.indexOf(".MOD") > 0`, not a suffix test.

*Source: [`LstObjectFileLoader.java`](https://github.com/PCGen/pcgen/blob/0e01fe87e245654bda826cc94550a8a6b5149b39/code/src/java/pcgen/persistence/lst/LstObjectFileLoader.java)*

### Which base loader you subclass changes error handling

`LstObjectFileLoader` catches `Throwable` per line, logs it and carries on. It also
supports `.MOD`, `.COPY` and `.FORGET`. `LstLineFileLoader` does none of that — one bad
line ends the file.

### A duplicate key is shelved, not reported

`AbstractReferenceManufacturer.addObject` keeps the first object active and puts the
second in a duplicates map. The complaint comes later, from `validateDuplicates`, and
only when the `UnconstructedValidator` disallows it.

## Verifying a dataset loads

PCGen has no "validate this PCC" command. The test harness is the substitute, and
[testing](testing.md) owns that subject, traps included.

## Related

- [How loading works](../start/how-loading-works.md) — the same path without Java
- [The token system](token-system.md) — what happens at each tag
- [Testing](testing.md) — running the data load test yourself
