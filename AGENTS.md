# AGENTS.md

`cui-test-value-objects` is a testing library for value objects, beans, builders, constructors, factory methods and
mappers. It tests properties and object contracts (equals, hashCode, toString, serialization), not behaviour.

Test classes extend `ValueObjectTest<T>`, `PropertyAwareTest<T>` or `MapperTest` and declare what to verify with the
annotations of `de.cuioss.test.valueobjects.api`. JUnit and `cui-test-generator` are compile-scope dependencies,
because consumers use them through this library. Feature documentation is in `src/site/asciidoc/`, and the
`package-info.java` files carry usage examples.

## Build

Use `./mvnw`, not `mvn`. The build runs on Java 25; CI builds with Java 25 and 27.

- Build and test: `./mvnw verify`
- One test class or method: `./mvnw test -Dtest=ClassName#methodName`
- Before committing: `./mvnw -Ppre-commit clean install`. It rewrites files (licence headers, OpenRewrite recipes,
  import order) and checks Javadoc. Review what it changed and commit it.
- Another release target: `-Dmaven.compiler.release=<version>`

## CI and Releases

`.github/workflows/maven.yml` only triggers and passes secrets to the reusable workflow of
`cuioss/cuioss-organization`, which also runs SonarCloud and deploys snapshots. Change the JDK matrix, Sonar or
deployment settings in `.github/project.yml` or in that repository, not in `maven.yml`.

Merging a change of `release.current-version` in `.github/project.yml` releases to Maven Central, so never run the
Maven release goals by hand. The release procedure is in `.claude/skills/release/SKILL.md`.

## Git Workflow

`main` is protected. Never push to it directly.

1. Create a branch (`feature/`, `fix/` or `chore/` prefix): `git checkout -b <branch-name>`
2. Commit: `git add <files> && git commit -m "<message>"`
3. Push: `git push -u origin <branch-name>`
4. Open the PR: `gh pr create --repo cuioss/cui-test-value-objects --head <branch-name> --base main --title "<title>" --body "<body>"`
5. Wait for CI and the automated review: `gh pr checks --watch`
6. Read the review comments, both inline (`gh api repos/cuioss/cui-test-value-objects/pulls/<pr-number>/comments`) and summary
   (`gh pr view <pr-number> --comments`). For each one:
   - clearly valid and fixable: fix it, commit, push, reply explaining the fix, and resolve the comment
   - disagree or out of scope: reply explaining why, then resolve the comment
   - uncertain (not 100% confident): ask the user before acting

   Every comment gets a reply (the fix, or the reason for not fixing) and is resolved.
7. Do not enable auto-merge unless the user explicitly asks. Wait for their approval.
8. After the merge: `git checkout main && git pull`
