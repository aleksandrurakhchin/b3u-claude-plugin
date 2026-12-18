---
name: sgdl-authoring
description: Rules for writing and fixing SGDL grammars (.sgr files) for the b3u.dev compiler. Use when the user writes, edits or debugs a grammar, when b3u_validate_grammar returns FAIL, or when a compiled parser behaves unexpectedly on valid input.
---

# Writing SGDL grammars for b3u.dev

SGDL (Source Grammar Definition Language) is the grammar language the
b3u.dev compiler reads. A grammar is one `.sgr` file. The connector's
`b3u_validate_grammar` tool checks a grammar and returns PASS or the
compiler's diagnostics; `b3u_compile_grammar` compiles it and delivers
the generated files. Validate before you compile. Pass the grammar as
text, never as a path.

## The shape of a grammar

```
-- a comment runs from `--` to the end of the line
(json
  (json ::=
    0 = "  METAACTBEG();" =
    value
    0 = "  METAACTEND();" =
  )

  (value    ::= object | array | str | num | trueLit | falseLit | nullLit )
  (str      ::= stringToken )
  (num      ::= integerToken )
  (trueLit  ::= 'true' )
  (falseLit ::= 'false' )
  (nullLit  ::= 'null' )

  (object   ::= '{' [ members ] '}' )
  (members  ::= pair { restPair } )
  (restPair ::= ',' pair )
  (pair     ::= str ':' value )

  (array    ::= '[' [ elements ] ']' )
  (elements ::= value { restValue } )
  (restValue ::= ',' value )
)
```

- The whole grammar is one parenthesised form: `(name rule rule ...)`.
  The name is the grammar's identifier; it names the generated files
  and defaults the unit name on b3u.dev.
- Each rule is `(lhs ::= body)`. The first rule is the start rule; its
  body is bracketed by the two action lines shown above, copied as is.
- Terminals are quoted: `'{'`, `'true'`. Non-terminals are bare
  identifiers that name another rule.
- Predefined token classes: `identifier`, `stringToken`, `integerToken`,
  `realToken` and a few more; the compiler's diagnostics name them when
  one is misused.
- `a | b | c` is an alternation of non-terminals. `[ x ]` is optional.
  `{ x }` repeats zero or more times. `( ... )` groups.

## The rules that cost a compile when broken

1. **Comments are `--`, not `;` or `#`.** A `;` comment makes the
   compiler read your comment as grammar.

2. **A rule name must not be spelled like a quoted terminal in the
   grammar.** `(entity ::= '(' 'entity' identifier ')')` is refused
   because `entity` is both a rule and a keyword. Name the rule
   `entityRule` (or any other spelling) and keep the terminal as it is.

3. **At most one `[ optional ]` per rule.** Three optionals in one rule
   are refused. To allow zero-or-one of each of several parts in any
   order, use the "at most once" iteration form:
   `(foo ::= '(' 'foo' { <a> | <b> | <c> } ')' )`, where `<x>` inside
   `{ }` means x may appear at most once.

4. **At most one `{ iteration }` per rule body.** A second iteration
   in the same rule compiles but the generated parser silently stops
   after the first one. Give each iteration its own rule:
   `(site ::= '{' clients subscriptions '}')`,
   `(clients ::= '{' { client } '}')`,
   `(subscriptions ::= '{' { subscription } '}')`.

5. **Alternatives must start with different tokens** (the grammar is
   LL(1)). If `a`, `b` and `c` all start with `'('`, the parser cannot
   choose between them. Put the distinguishing keyword first in each,
   or merge them into one rule with the shared prefix and a trailing
   choice.

6. **A bare-terminal choice must be parenthesised or extracted.**
   `(kind ::= 'none' | 'jwt')` at the top of a rule body is refused;
   write `(kind ::= ('none' | 'jwt'))` or give each literal its own
   rule (`noneLit ::= 'none'`) and alternate the rules.

7. **Wrap a trailing optional iteration in explicit terminals.** End a
   rule with `'(' { <a> | <b> } ')'` rather than a bare `{ <a> | <b> }`;
   the parser then stops on the closing `')'` instead of guessing from
   what follows.

8. **An iteration cannot be the only thing in a rule body between the
   action lines.** Put at least one terminal around it, or move the
   iteration into a rule of its own.

9. **Do not name a rule after a C++ reserved word** (`class`, `int`,
   `template`, `new`, `delete`, `operator`, `default`, ...). The rule
   becomes a method name in the generated C++ parser.

10. **A terminal's spelling may be any characters** inside the quotes,
    but keep rule names to letters, digits and underscores.

## How to read a FAIL

`b3u_validate_grammar` returns `{"unit": ..., "verdict": "FAIL",
"diagnostics": "..."}`. The diagnostics are the compiler's listing;
look for lines marked `*** error ***`: each names what the compiler
expected and where. An input that is not a grammar at all is refused
with a short message; a grammar with a mistake gets a line-level
diagnostic. Fix the first error, validate again; later errors are
often consequences of the first.

## After a PASS

Compile with `b3u_compile_grammar` (same text, optional `unit`,
optional `langs` subset of cpp/python/js/rust/java). Read individual
generated files with `b3u_get_artifact`; the member list carries each
file's sha256. The generated C++ parser sources need the compiler's
runtime, which b3u.dev does not ship, by design; the per-language
SCB API packages (`b3u_list_packages`, `b3u_get_package_url`) are what
reads the compiled grammar binaries from your own code; the CCS SCB
User's Guides on b3u.dev/docs show how, one edition per language.

---

*This skill was written with AI assistance from the author's notes; the
rules are the author's, each one measured on the b3u.dev compiler.*
