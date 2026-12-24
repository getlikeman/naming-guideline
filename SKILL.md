---
name: naming-guideline
description: Audit a project's naming, or name one identifier. Use when asked to audit, review or clean up the names in a codebase, folder or diff, and whenever you name or rename a variable, function, boolean, event handler, type or API method.
license: MIT
---

# Naming guideline

The rules come from [naming-cheatsheet](https://github.com/kettanaito/naming-cheatsheet) and hold
for any language.

- **Naming or renaming something yourself**: put the name through every row of [Rules](#rules).
- **Auditing names that already exist**: follow [Audit](#audit).

When sources disagree, the project's own convention wins, then the language's standard, then this
file. Getters in Go and Rust, for example, have no `get`: `owner()`, not `getOwner()`.

## Audit

An audit reads and reports. Renaming is a separate job that starts when the user picks findings.

1. **Scope.** Take the folder, files or diff the user named, or else the whole project. List its
   files with `git ls-files` and set aside the ones nobody names by hand: generated, vendored and
   minified code, build output, lockfiles.
   *Done when* you have a count of files to check and a list of what you set aside.

2. **Convention.** Find what this project has already decided: linter naming rules, `AGENTS.md`,
   `CONTRIBUTING.md`, a glossary. Where nothing is written, what most of the code does is the
   convention; where the code is split, the language's standard decides. If the linter checks names,
   run it and leave those findings to it.
   *Done when* you can state the convention for each kind of name (file, value, function, boolean,
   event handler, type, constant) and where you found it.

3. **Vocabulary.** Search the whole scope for the verbs that start function names and count them.
   Do the same for the nouns of the main domain things. Look for **drift**: two words for one job
   (`getUser`, `fetchUser`, `loadUser`) or one word for two jobs. Reading file by file misses it.
   *Done when* you have the counted list, with each suspected drift marked.

4. **Check.** Read every file in full and put each name it declares through every row of
   [Rules](#rules). Judge a name against what the code does: read the function's body before you
   judge its verb, and the places that use a boolean before you judge the boolean. Confirm or drop
   each drift from step 3 the same way. If you have subagents, give each one a folder and the results
   of steps 2 and 3.
   *Done when* every file from step 1 is checked. If you stopped earlier, the report lists the files
   you did not check.

5. **Prove.** Keep a finding only if you can fill in every column of the report for it. Drop it if
   the name is one of the [names to leave](#names-to-leave), or if the proposed name is already taken
   in that scope. **S-I-D** and **Shape** are judgement calls, so keep one only if you can say what
   the current name makes a reader get wrong. A name you merely like better is not a finding.
   *Done when* every finding left has a line you have read and a new name that is free.

6. **Report** in the form below.

### Report

Open with the number of files checked, the number of findings, and the few to **rename first**: the
ones that could lead someone to write wrong code. Then one row per name, in three groups, worst first:

- **Misleading**: a reader expects the wrong behaviour, type or number.
- **Inconsistent**: one thing has two names, one name has two meanings, or the name breaks the
  project's convention.
- **Unclear**: a reader has to look up what it means.

| Where | Now → proposed | Rule | What the code does | Reach |
| --- | --- | --- | --- | --- |
| `src/user/api.ts:42` | `getUser` → `getOrCreateUser` | Action | inserts a user when none matches | 6 files |
| `src/cart/types.ts:8` | `itms` → `items` | Contraction | the products in the cart | contract: orders API |

**Reach** is the number of files that use the name. Write **contract** when something outside this
code reads it: an API field, database column, environment variable, URL parameter, storage key, event
name, or export of a published package. Renaming a contract breaks that reader, so say who it is.

The same problem in many places (`btn` in 14 files) is one row with the count. Good names make a short
report, and "no findings" is a result.

Close with the conventions from step 2 and their sources, what you set aside, and what you did not
check.

### Names to leave

- **Fixed by someone else**: names a framework, library or platform requires (`loader`,
  `getServerSideProps`, the `disabled` prop) and fields that mirror an API payload or a database.
- **Normal in their short form**: `id`, `url`, `api`, `html`, `db`; the language's idioms, such as `i`
  in a loop, `e` for an event, or `err` and `ctx` in Go; the terms in the project's glossary.
- **Split on purpose**: `fetch` for the network and `get` for memory is a convention if the project
  keeps to it. Only the names that break the split are findings.

## Rules

| Rule | Broken when | Bad → good |
| --- | --- | --- |
| **English** | the word is from another language | `primerNombre` → `firstName` |
| **Convention** | the case or form differs from other names of its kind | `page_count` beside `shouldUpdate` → `pageCount` |
| **S-I-D**: short, intuitive, descriptive | you need the code to learn what it means, a word is made up, or a word adds nothing | `a` → `postCount`, `shouldPaginatize` → `shouldPaginate` |
| **Contraction** | letters are missing from a word | `onItmClk` → `onItemClick`, `btn` → `button` |
| **Context** | it repeats the class, module, component or type it sits in, and reads well without that | `MenuItem.handleMenuItemClick` → `MenuItem.handleClick`, `Device.deviceName` → `Device.name` |
| **Result** | the code that uses it has to negate it | `disabled={!isEnabled}` → `disabled={isDisabled}` |
| **Number** | a singular holds many, or a plural holds one | `friend = ['Bob', 'Tony']` → `friends`; a map keyed by id is `friendById` |
| **Shape** | a function does not follow [A/HC/LC](#functions-ahclc) | `userMessages()` → `getUserMessages()` |
| **Action** | the verb is not the one for what the body does | see [Actions](#actions) |
| **Prefix** | a boolean does not read as a yes or no question, or a boundary or transition is not marked | see [Prefixes](#prefixes) |

### Functions: A/HC/LC

```
prefix? + action (A) + high context (HC) + low context? (LC)
```

`getUserMessages` is `get` + `User` + `Messages`. `shouldDisplayMessage` is `should` + `Display` +
`Message`.

The high context carries the meaning, so order matters: `shouldUpdateComponent` says you update the
component, while `shouldComponentUpdate` says the component updates itself and you decide when. Leave
the context out where the language implies it: `filter(list, predicate)`, not `filterArray`.

### Actions

| Verb | What the body does |
| --- | --- |
| `get` | returns data, at once or async, and changes nothing |
| `set` | replaces a value with the one it is given |
| `reset` | puts a value back to its initial state |
| `add` / `remove` | puts a thing into a destination or takes it out; the thing still exists: `removeFilter(name, filters)` |
| `create` / `delete` | brings a thing into existence or erases it for good: `deletePost(id)` |
| `compose` | builds new data from the data it is given: `composePageUrl(name, id)` |
| `handle` | responds to an event; in React the prop is `onRowClick` and the function passed to it is `handleRowClick` |

To choose between `remove` and `delete`, look at the opposite: you `add` a thing *to* somewhere, but
you `create` it with no destination. Any other verb is fine when it says what the body does.

### Prefixes

| Prefix | Marks |
| --- | --- |
| `is` | a characteristic or state: `isBlue`, `isLoading` |
| `has` | possession of a value or state: `hasProducts`, not `isProductsExist` |
| `should` | a condition tied to an action: `shouldUpdateUrl` |
| `min` / `max` | a boundary: `minPosts`, `maxPosts` |
| `prev` / `next` | the state before or after a change: `prevPosts`, `nextPosts` |

## Renaming what the user picked

1. Rename with the language server or another syntax-aware tool, so the same text elsewhere stays.
2. Search for the old name as plain text to find it in tests, docs, strings and config.
3. Run the typecheck, linter and tests.

*Done when* the checks pass and you can explain every remaining hit of an old name. Rename a contract
only when the user picked that row.
