In a Scala project, we can use our desired version of a managed dependency in SBT, including the latest integration release, milestone release, or other versions.

```
libraryDependencies += "org.foobar" %% "foobar" % "version"
```

We can set desired version as follow:

- `latest.integration`
- `latest.[any status]`, such as latest.milestone
- We can end the revision with a `+` character. This selects the latest subrevision of the dependency module. For instance, if the dependency module exists in revisions `1.0.3`, `1.0.7`, and `1.1.2`, specifying `1.0.+` as your dependency will result in 1.0.7 being selected.
- We can use “version ranges,” as shown in the following examples:
  - `[1.0,2.0]` matches all versions greater or equal to `1.0` and lower or equal to `2.0`.
  - `[1.0,2.0[` matches all versions greater or equal to `1.0` and lower than `2.0`.
  - `]1.0,2.0]` matches all versions greater than `1.0` and lower or equal to `2.0`.
  - `]1.0,2.0[` matches all versions greater than `1.0` and lower than `2.0`.
  - `[1.0,)` matches all versions greater or equal to `1.0`.
  - `]1.0,)` matches all versions greater than `1.0`.
  - `(,2.0]` matches all versions lower or equal to `2.0`.
  - `(,2.0[` matches all versions lower than `2.0`.

References: 
- http://alvinalexander.com/scala/sbt-how-to-control-managed-dependencies-versions