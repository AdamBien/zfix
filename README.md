# zfix

Zero-dependency, single-file Java script that proves a bug fix. It runs the new test with the code of the last commit, where the test has to fail, and then all tests with the fix, where none may fail.

A test that was written together with a fix, and only ever ran with it, may pass without the fix too. Then it does not guard against the bug.

## Usage

Run it in the folder of a project, before you commit:

```bash
zfix
```

1. Write a test that fails because of the bug.
2. Run `zfix`. It confirms that the test catches the bug, and shows why the test fails. Check that this is the bug you mean.
3. Make the smallest change that removes the cause.
4. Run `zfix` again. It exits with 0 when the fix is proven.
5. Commit the fix together with its test.

| Exit code | Meaning |
|---|---|
| 0 | the changed test fails without the fix, and all tests pass with it |
| 1 | not yet: no test has changed, no test catches the bug, the fix is missing, or a test fails with it |
| 2 | it cannot be checked, for example because the code does not compile |

`zfix` commits nothing and leaves your working folder, your git index and your JAR alone. It builds in a temporary folder that it removes at the end.

## Installation

Requires Java 25, git, and [zunit](https://github.com/AdamBien/zunit) on the PATH.

```bash
git clone https://github.com/AdamBien/zfix
cd zfix
chmod +x zfix
sudo ln -s "$(pwd)/zfix" /usr/local/bin/zfix
```

## Project Layout

`zfix` looks for the files where [zb](https://github.com/AdamBien/zb) and zunit do:

| Files | Folders, the first that exists |
|---|---|
| sources | `src/main/java`, `src` |
| resources, optional | `src/main/resources`, `resources` |
| tests, `*Test.java` and `*IT.java` | `src/test/java`, `test` |

- The project can be a subfolder of the git repository.
- A `version.txt` in the project folder gets onto the classpath, as in the JAR that zb builds.
- Other folders or dependencies configured in `.zb` are not supported.

## New API

A test that does not compile with the last commit proves nothing, so `zfix` rejects it. Test the bug through methods that already exist.

Two files are exceptions, because they specify and fix nothing: a changed `package-info.java` or `Requirement.java` is added to the last commit. So a test can name a new requirement of an [SBCE](https://airails.dev) spec.

## References

- [zunit](https://github.com/AdamBien/zunit) — Zero-dependency test runner
- [zb](https://github.com/AdamBien/zb) — Zero-dependency Builder
- [zcl](https://github.com/AdamBien/zcl) — Zero-dependency Colour Logger
- [airails.dev](https://airails.dev) — AI-powered Development
