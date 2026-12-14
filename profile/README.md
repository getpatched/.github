# GetPatched

![GetPatched security-fix workflow](https://raw.githubusercontent.com/getpatched/.github/refs/heads/main/profile/banner.png)

### Security fixes for software that still matters.

GetPatched backports public upstream security fixes to selected distribution packages. Check the [live catalogue](https://getpatched.dev/packages) for the exact release, architecture, version and availability before [installing a package](https://github.com/getpatched/docs/blob/main/guides/apt.md).

## How releases work

1. [Request a package or a public fix](https://getpatched.dev/requests). Maintainers check the public source and whether the distribution already supplies the fix.
2. Build the original and patched packages. Review the installed test results, package identity and provenance independently.
3. After the required checks and signed tag approval, merge the [final Platform release PR](https://github.com/getpatched/docs/blob/main/guides/releases.md) to start automated verification, rebuilding and signed distribution.
4. Some packages go directly to public APT after checks. Others have at least seven days of sponsor access from confirmed early availability. The same bytes then become eligible for public release.

## Project repositories

- [Handbook](https://github.com/getpatched/docs) and [issue goal for maintainers](https://github.com/getpatched/requests/blob/main/GOAL.md)
- [Platform](https://github.com/getpatched/platform) and [verification evidence](https://github.com/getpatched/platform/blob/main/EVIDENCE.md)
- [Package template](https://github.com/getpatched/packaging-template) and [shared tests](https://github.com/getpatched/actions)

## Support and scope

Support covers selected packages and targets only. A source recipe or successful build alone does not establish signed availability. GetPatched uses public sources, excludes Ubuntu Pro/ESM packages and is independent of Canonical.

[![advertisement](https://ads.servead.net/i/969efeda-1172-4bc3-b016-8963311ffd5e.svg)](https://ads.servead.net/c/969efeda-1172-4bc3-b016-8963311ffd5e)
