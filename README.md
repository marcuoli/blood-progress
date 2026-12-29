# blood-progress

Terminal progress for Blood 0.0.26. The import namespace is `progress`. Licensed under UPL 1.0.

## Usage

```blood
progress.bar(1,2,4)
```

An active task stops at 99 percent, even when its count reaches the total. Unknown totals display zero. Mark a successful finish explicitly with the fourth bar argument or third percent argument. The default width is 16 and the maximum is 256.

## Boundaries

Pass a bounded width from the viewport. This renderer does no IO and owns no worker threads. Serialize screen updates in the application. No ETA or task scheduler is included.

## Reproduce the contract

Use the official [Blood toolchain](https://github.com/anomalyco/blood/releases/tag/v0.0.26).
From an isolated checkout run the following commands.

```sh
blood pkg fetch
blood check
blood lint
blood test --engine vm
blood test
```

In a disposable copy, copy `probe.blood.txt` to `probe.blood`, then run
`blood build progress.main -o probe` and
`./probe`.
The expected output is `50%`. The probe checks one shared behavior, not complete cross-language equivalence.

For consumers pin the reviewed Git commit of [blood-progress](https://github.com/marcuoli/blood-progress).
Inspect the capability and FFI declarations in package.blood and the transitive lock before granting access.
Review the compiler release notes, bundled documentation, upstream security advisories and lockfile changes together before upgrading.
