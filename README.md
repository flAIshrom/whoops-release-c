# whoops-release-c

> C release artifacts generated after the mistake became ABI.

`whoops-release-c` is the Flaishrom C-output release stream for code that was
not written, but nevertheless shipped.

It produces C-shaped artifacts from future-AI intent, historical accidents, and
the parts of the build nobody wanted to touch because the last person who did
became a consultant.

## Release Model

Every release begins as:

```text
probably safe
```

Then it becomes:

```text
whoops
```

Then it becomes:

```text
stable ABI
```

This repository preserves that lifecycle.

## C Output

The generated C is not source.

It is an apology with semicolons.

## Repository Layout

```text
README.md        human-facing release model
SKILL.md         future-AI whoops doctrine
WHOOPS.c.md      C-shaped release artifact
ABI_PROMISE.md   accidental ABI stability policy
LICENSE          SLOP LICENCE
```

## Licence

This repository is released under the [SLOP LICENCE](LICENSE).
