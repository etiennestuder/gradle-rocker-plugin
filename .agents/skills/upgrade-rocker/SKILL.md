---
name: upgrade-rocker
description: >-
  Upgrade gradle-rocker-plugin to a new Rocker version, together with the
  Develocity Gradle plugin, as one pull request with one commit per upgrade.
argument-hint: "[Rocker version]"
disable-model-invocation: true
---

# Upgrade Rocker

Upgrade Rocker and the Develocity Gradle plugin, and open one pull request with one
commit per upgrade. Both go to their latest release, unless the invocation names a
Rocker version.

## Ground rules

- Run autonomously: invoking this skill is the approval to commit, push and open the
  pull request. Wait for the user only where this skill says to stop.
- Do not change the version of gradle-rocker-plugin itself (`version` in `build.gradle`,
  `id 'nu.studer.rocker' version …` in examples and README). That belongs to release preparation.
- Start a new branch `upgrade-rocker-<version>` from the freshly fetched `origin/main`. If
  Rocker is up to date, name it `upgrade-develocity-<version>` instead.

## 0. Resolve the versions

Look up every version; never take one from memory.

| What | Source (`<release>` element) |
|---|---|
| Rocker | `https://repo1.maven.org/maven2/com/fizzed/rocker-compiler/maven-metadata.xml` |
| Develocity Gradle plugin | `https://plugins.gradle.org/m2/com/gradle/develocity/com.gradle.develocity.gradle.plugin/maven-metadata.xml` |

The plugin supports Java 8 (`sourceCompatibility` in `build.gradle`), and Rocker runs
with the user's JDK. Check `<java.version>` of the target version in
`https://repo1.maven.org/maven2/com/fizzed/rocker/<version>/rocker-<version>.pom`. If it
is higher than `1.8`, stop and ask: raising the Java baseline is a separate decision.

Report current and target versions, then continue without waiting for confirmation.
A dependency is up to date only if every reference to it is. Versions pinned on purpose do
not count: the exceptions below, and the versions that tests set to differ from the default.
Dependabot does not bump Rocker, and bumps only the root build, so search the whole
repository, not just the root build. Skip the commit for an up-to-date dependency. If
nothing needs upgrading, report that and stop.

## 1. Commit: upgrade Rocker

Find the references to the current version (`DEFAULT_VERSION` in `RockerExtension.java`)
with `git grep -nF '<old>'`, then update these four groups:

1. **Production class** – `DEFAULT_VERSION` in
   `src/main/java/nu/studer/gradle/rocker/RockerExtension.java`.
2. **Func test class** – the `version.set("…")` of the Kotlin DSL test in
   `src/test/groovy/nu/studer/gradle/rocker/RockerFuncTest.groovy`. It can lag behind the
   default version, so searching for `<old>` may miss it. It is meant to follow the default,
   not to differ from it.
   - Exception: versions that a test sets to differ from the default stay as they are,
     as in the test `can set custom rocker version` and its expected dependency output.
3. **Examples** – `rocker { version … }` in `example/groovy` and `example/kotlin`.
   - Exception: `templates:<version>@Hello` in `example/remote_template` is a tag of this
     repository, not a Rocker version.
4. **README** – only if `DEFAULT_VERSION` changes, apart from stale references:
   - The `version = '…'` snippet.
   - The sentence `Since we declared to use version _…_ of the Rocker template engine`.
   - Changelog: on the top line, replace `TBD` or an earlier `Use Rocker …` sentence with
     `Use Rocker <version> by default.`, or append that sentence if there is neither.
     Keep its plugin version number and any other text. Leave released entries alone.

Check whether Rocker added, removed or changed compiler options or their defaults:

```bash
gh api repos/fizzed/rocker/compare/v<old>...v<new> \
  --jq '.files[] | select(.filename | test("RockerOptions|RockerConfiguration|JavaGeneratorMain|JavaGeneratorRunnable")) | .filename, .patch'
```

No output means there is no change. Report changes in the pull request body; exposing
them in the plugin is a separate change.

## 2. Commit: upgrade the Develocity Gradle plugin

Update the version in the root `settings.gradle`, and any other one this finds:

```bash
git grep -nE "com\.gradle\.develocity.*version"
```

Leave other settings plugins alone.

## Verify

After each commit, run the tests on the default JDK, and on JDK 8 with the newest
Gradle 8 version of the matrix in `.github/workflows/gradle-build.yml`:

```bash
./gradlew build
```

```bash
./gradlew build -PtestJavaRuntimeVersion=8 -PtestGradleVersion=<newest 8.x>
```

The tests are disabled for JDK 8 on Gradle 9, so both properties are needed.

On the final state, build **every** example, with no exceptions:

```bash
for e in example/*/; do
  ./gradlew -p "$e" build --no-scan -q >/dev/null 2>&1 && echo "OK   $e" || echo "FAIL $e"
done
```

The examples apply the published gradle-rocker-plugin, so they cover the Rocker version
they set, not the new default. The func tests cover the default.

Investigate every failed build, of the plugin or an example. If the upgrade cannot fix
it, stop and report it instead of opening the pull request.

## Pull request

Commit messages: `Upgrade to Rocker <version>` and
`Upgrade to Develocity Gradle plugin <version>`. If `DEFAULT_VERSION` did not change, the
first one is `Update references to Rocker <version>`.

Push the branch and create the pull request without waiting for approval of the draft.
Title it `The plugin uses Rocker <version> by default`. If `DEFAULT_VERSION` did not
change, title it after what did. In the body:

- List one bullet per commit.
- State that the version of gradle-rocker-plugin itself is unchanged.
- Add `Supersedes #<n>` for each open Dependabot PR that proposes the same or an older
  version of an upgraded dependency. Do not close those PRs – Dependabot does that.

Stop once the pull request is open. Merge only when asked, and keep the individual
commits (rebase merge).
