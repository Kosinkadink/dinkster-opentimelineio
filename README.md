# dinkster-opentimelineio

Downstream binary builds of [OpenTimelineIO](https://github.com/AcademySoftwareFoundation/OpenTimelineIO).
We build these wheels because [OpenTimelineIO 0.18.1](https://pypi.org/project/opentimelineio/0.18.1/#files)
does not provide binaries for Dinkster's CPython 3.14 runtime or Windows ARM64.
The PyPI distribution is `dinkster-opentimelineio`; Python code still uses
`import opentimelineio`. Do not install this distribution alongside upstream
`opentimelineio`: they own the same import package and console commands.

For the app, start with the [Dinkster guide](https://github.com/Kosinkadink/Dinkster).
Do not add wheels by hand to a managed Dinkster environment.

## Try the published wheel

Use a fresh virtual environment with a [supported CPython](#wheel-matrix).
These commands install a binary from PyPI and show both version numbers:

```sh
python -m pip install --only-binary=:all: dinkster-opentimelineio
python -c "from importlib.metadata import version; import opentimelineio as otio; print(version('dinkster-opentimelineio'), otio.__version__)"
```

For `0.19.0`, expect `0.19.0 0.19.0.dev1`. The first number identifies the
wheel release; the second identifies the OTIO source it contains.

This checkout contains build scripts and pins, not an installable copy of
OTIO. For packaging checks, use Python 3.14 as in CI and install `packaging`
and `ruff` in a separate development environment.

## Versions and source

`source.json` records the exact upstream repository, commit, original version
and downstream distribution version. The initial source is upstream's
`0.19.0.dev1` snapshot, not an upstream stable release. Our distribution uses
normal versions starting at `0.19.0`, not post releases. The major.minor tracks
upstream's major.minor; our patch digit increments for every repack of a newer
upstream commit (`0.19.1`, `0.19.2`, ...), independently of upstream patch numbers.
Packaging corrections also need a new downstream patch version; never reuse a
published version. Versions have no PyPI-incompatible local version label.
The Git tag is `v` followed by the exact downstream version in `source.json`.

| Identity | Initial release value |
| --- | --- |
| Distribution `dinkster-opentimelineio` | `0.19.0` |
| Runtime `opentimelineio.__version__` | `0.19.0.dev1` |
| Upstream commit | `4524367491df94841cbf48ade184b818d2dc6354` |

`importlib.metadata.version('dinkster-opentimelineio')` returns the downstream
distribution version. `opentimelineio.__version__` deliberately retains the
upstream version because OTIO uses it for schema compatibility labels.
Submodules are checked out recursively at their upstream pins. Release artifacts
include source/submodule provenance, wheel SHA256SUMS and the upstream license.

## Wheel matrix

Every release contains fifteen regular CPython wheels (not free-threaded or abi3):

| Target | CPython | Hosted runner | Wheel platform |
| --- | --- | --- | --- |
| Linux x86_64 | 3.12, 3.13, 3.14 | ubuntu-24.04 | manylinux2014 x86_64 |
| Linux aarch64 | 3.12, 3.13, 3.14 | ubuntu-24.04-arm | manylinux2014 aarch64 |
| Windows x64 | 3.12, 3.13, 3.14 | windows-2022 | win_amd64 |
| Windows ARM64 | 3.12, 3.13, 3.14 | windows-11-arm | win_arm64 |
| macOS arm64 | 3.12, 3.13, 3.14 | macos-15 | macosx_11_0_arm64 or newer |

All builds and upstream unittest runs execute natively on hosted runners.
Windows builds install zlib with vcpkg and repair wheels with delvewheel.
Linux uses auditwheel through cibuildwheel; macOS uses its delocate repair.
Intel macOS, musllinux, PyPy and abi3 are not built.

`ci.yml` builds cp314 on Linux x86_64 and Windows x64 on pull requests and main.
`release.yml` rehearses all fifteen wheels on pull requests changing its build
files, and builds/releases/publishes on version tags. PR rehearsals upload
`release-wheels` artifacts but skip both GitHub release creation and PyPI
publication. There is no manual dispatch trigger. Both workflows use `build.yml`
so repair and testing behavior stay synchronized.

## Repin and release

1. Select an upstream commit, read its changes and record its full SHA and
   original setup.py version in `source.json`. Increment the downstream version.
2. Review the pinned setup.py and submodules. `scripts/prepare_source.py` checks
   the commit/submodule identities and fails if the expected source fields
   changed; update it deliberately when upstream packaging changes.
3. Open a pull request. Require reduced CI plus the full release rehearsal;
   inspect all fifteen wheel identities, upstream tests and installed imports.
   Run local checks with `python -m unittest discover -s tests` (requires
   `packaging`), plus the repository's Python lint/format checks.
4. After review and merge, confirm the trusted publisher below is registered.
   An authorized release operator pushes the version tag at the approved
   landed commit. Do not tag or publish merely to test the workflow.
5. Inspect the tag run, GitHub release assets and PyPI files. Download binary
   wheels for each supported Python/platform, then test native imports.
   Never replace a published version; fix the pin/build and increment the
   downstream patch number for the next release.

The pinned upstream setup.py lacks a `win-arm64` CMake generator mapping.
Source preparation adds `win-arm64: ARM64` beside its existing x64 mapping;
without it, Windows ARM64 fails before CMake generation. This build-only fix
does not alter OTIO runtime or schema code. macOS sets
`CMAKE_OSX_ARCHITECTURES=arm64` to avoid upstream's universal2 default. Distribution
name/version overrides are packaging-only; upstream attribution is retained.

## Trusted publisher

Check these values against the project's PyPI trusted publisher:

| Field | Value |
| --- | --- |
| PyPI project | dinkster-opentimelineio |
| GitHub owner | Kosinkadink |
| GitHub repository | dinkster-opentimelineio |
| Workflow filename | release.yml |
| GitHub environment | pypi |

The publish job alone receives `id-token: write` and uses
`pypa/gh-action-pypi-publish` in environment `pypi`. No API token or password is
needed. Release assets are attached before the publication job runs; a failed
publication does not erase built wheels or their provenance.

## Acknowledgements and license

The Academy Software Foundation's OpenTimelineIO contributors provide the
timeline model, serialization and Python bindings. Dinkster maintains this
wheel build and platform matrix. Send packaging fixes and proposals here.

OpenTimelineIO is Apache-2.0 licensed. The 0.19.0 wheels carry `LICENSE.txt`
and `NOTICE.txt`. The [GitHub release](https://github.com/Kosinkadink/dinkster-opentimelineio/releases/tag/v0.19.0)
attaches `OpenTimelineIO-LICENSE.txt` separately. These notices describe
OTIO; this repository has no separate license file for its build scripts.
