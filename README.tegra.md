# Tegra kernel packaging

Use the exact signed Fedora source RPM in the integration lock with
`tegra-layer.toml`, its listed patches and configuration. The inherited
dist-git files at `54627716a0d82233d55b4d095255a033d31d84f4` are historical.
The integration stager uses the spec, upstream archive and distribution
patch in the selected SRPM. This keeps the release build independent of a
full Linux Git checkout.

## Inspect or refresh the source changes

The SRPM's distribution patch reproduces all 81 paths it changes in
`kernel-7.3.8-0`. The RPM supplies `Makefile.rhelver` separately. The
Git-only ignore file, CI file and lowercase makefile are outside that
patch. Verify this boundary again at each Fedora refresh.

Generate each mail with
`git format-patch --stdout --no-signature --no-stat --full-index --binary -1 <commit>`
in dependency order. Avoid hand edits. If the spec needs a separate
adaptation, keep it in `tegra-packaging.patch`. Stage the signed input,
compare the effective source files and review the config and build ID.
Changing an already distributed build requires a fresh release identity.

`kernel-local` disables the native Tegra display/capture consumers that cannot
use NVIDIA's replacement host1x interface. Their removal is a configuration
choice in our kernel RPM, not deletion of files owned by an installed RPM.
The OOT headless DRM render/syncpoint interface remains separately packaged.

The image must use this exact kernel release and matching module packages.
Source/devel packages are required for akmod builds; cross-built host tools
must not be advertised as usable native aarch64 kernel-devel tools.

## 64 KiB release ABI

The 7.3.8 layer selects 64 KiB base pages, 48-bit virtual addresses and
three translation levels. Build 9 sorts above both earlier build 8 variants.
Rebuild both external module families for the new kernel ABI. Preserve
a separate bootable 4 KiB kernel and its modules for legacy peer memory.
Check the generated configuration for CONFIG_ARM64_64K_PAGES=y,
CONFIG_ARM64_VA_BITS=48 and CONFIG_PGTABLE_LEVELS=3 before packaging.
