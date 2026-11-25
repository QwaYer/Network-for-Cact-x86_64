# ==============================================================================
# Network-for-Cact — Meson build system (aggregator)
# ==============================================================================
#
#   meson setup build-meson
#   ninja -C build-meson stage       # build every driver in drivers.list and
#                                    # copy its *.cctk into <local_repo>/lib
#   ninja -C build-meson distclean
#
# This repository owns no driver sources: every driver under drivers/ is an
# independent Meson project with its own cross file, so this aggregator only
# drives them — the same way CactOS-x86_64 drives the sibling driver repos.
# ==============================================================================

project('cactos-network',
  version: '2.0.0',
  meson_version: '>=1.0.0')

fs = import('fs')
bash = find_program('bash')
ninja = find_program('ninja')

src_root = meson.project_source_root()

# Path options are relative to this repository's root unless absolute.
_kern = get_option('kern_root')
kern_root = _kern.startswith('/') ? _kern : src_root / _kern
_local = get_option('local_repo')
local_repo = _local.startswith('/') ? _local : src_root / _local

# drivers.list is this repository's own manifest: one drivers/ subdirectory per
# line ('#' comments and blank lines ignored).
_driver_list = src_root / 'drivers.list'
if not fs.exists(_driver_list)
  error('driver list not found: ' + _driver_list)
endif
_drivers = []
foreach _line : fs.read(_driver_list).split('\n')
  _name = _line.split('#')[0].strip()
  if _name != ''
    _drivers += _name
  endif
endforeach

_opts = '-Dkern_root="' + kern_root + '" -Dlocal_repo="' + local_repo + '"'

# Configure the driver's project on first use, then run a target in it.
_step_tpl = ('d="@0@"; ' +
             'if [ ! -f "$d/build-meson/build.ninja" ]; then ' +
             'meson setup "$d/build-meson" "$d" --cross-file "$d/cross/x86_64-cact-clang.ini" @1@; ' +
             'else meson configure "$d/build-meson" @1@ > /dev/null; fi; ' +
             ninja.full_path() + ' -C "$d/build-meson" @2@; ')

_script_stage = ''
_script_clean = ''
foreach _d : _drivers
  _dir = src_root / 'drivers' / _d
  if not fs.exists(_dir / 'meson.build')
    error('driver not found: ' + _dir + ' (listed in drivers.list)')
  endif
  _script_stage += _step_tpl.format(_dir, _opts, 'stage')
  _script_clean += (
    'if [ -d "' + _dir + '/build-meson" ]; then ' +
    ninja.full_path() + ' -C "' + _dir + '/build-meson" clean; fi; ')
endforeach

# Meson reserves the name "install" for itself, hence "stage".
run_target('stage',
  command: [bash, '-c', 'set -e; ' + _script_stage])

# Meson reserves "clean".
run_target('distclean',
  command: [bash, '-c', 'set -e; ' + _script_clean])

# ------------------------------------------------------------------------------
# netdrvrepo — the network driver archive GRUB hands over as the `netdrvrepo`
# Multiboot2 module and the kernel serves in place as /dev/netdrvrepo.
# ------------------------------------------------------------------------------
#
#   ninja -C build-meson netdrvrepo    # → netdrvrepo.tar.zst (repository root)
#
# Every driver in drivers.list is compiled, its .cctk signed (the kernel refuses
# an unsigned or stale-vermagic module) and packed under usr/lib/modules/ into a
# ustar+zstd archive — the same shape as firmrepo.tar.zst, so zstd+tar can
# stream one member out of /dev/netdrvrepo on demand and modload maps it.
#
# These modules deliberately do NOT go through <local_repo>/lib: the network
# set rides on its own boot module, so the localbinrepo image is not what
# carries them.  The archive is built at the repository root, next to the
# sources, and is gitignored (it is a build product).
netdrvrepo_tar   = src_root / 'netdrvrepo.tar.zst'
netdrvrepo_stage = src_root / 'build-meson' / 'netdrvrepo'
netdrvrepo_moddir = netdrvrepo_stage / 'usr' / 'lib' / 'modules'

signer  = kern_root / 'tools' / 'cact_sign.py'
python3 = find_program('python3')
zstd    = find_program('zstd')

_script_netdrv = (
  'set -o pipefail; ' +
  'rm -rf "' + netdrvrepo_stage + '"; mkdir -p "' + netdrvrepo_moddir + '"; ')

foreach _d : _drivers
  _dir = src_root / 'drivers' / _d
  # Configure on first use, then build the driver's default target (its .cctk)
  # and collect it by extension — the module file name is the driver's own
  # business, not this aggregator's.
  _script_netdrv += (
    'd="' + _dir + '"; ' +
    'if [ ! -f "$d/build-meson/build.ninja" ]; then ' +
    'meson setup "$d/build-meson" "$d" --cross-file "$d/cross/x86_64-cact-clang.ini" ' +
    _opts + '; else meson configure "$d/build-meson" ' + _opts + ' > /dev/null; fi; ' +
    ninja.full_path() + ' -C "$d/build-meson"; ' +
    'cp -f "$d/build-meson"/*.cctk "' + netdrvrepo_moddir + '/"; ')
endforeach

# Sign, then pack with a read-back so a half-written archive (which would boot
# fine and only surface later as an empty /dev/netdrvrepo) is not left behind.
_script_netdrv += (
  'count=$(ls "' + netdrvrepo_moddir + '"/*.cctk 2>/dev/null | wc -l); ' +
  'if [ "$count" -eq 0 ]; then ' +
  'echo "netdrvrepo: no .cctk built — nothing to pack" >&2; exit 1; fi; ' +
  'for f in "' + netdrvrepo_moddir + '"/*.cctk; do ' +
  python3.full_path() + ' "' + signer + '" "$f"; done; ' +
  'want=$(tar --format=ustar -C "' + netdrvrepo_stage + '" -cf - usr | tar -tf -); ' +
  'rm -f "' + netdrvrepo_tar + '"; ' +
  'tar --format=ustar -C "' + netdrvrepo_stage + '" -cf - usr | ' +
  zstd.full_path() + ' -3 -q -o "' + netdrvrepo_tar + '" -; ' +
  'if ! got=$(' + zstd.full_path() + ' -dc "' + netdrvrepo_tar + '" | tar -tf -); then ' +
  'echo "netdrvrepo: the packed archive is not readable — dropping ' + netdrvrepo_tar + '" >&2; ' +
  'rm -f "' + netdrvrepo_tar + '"; exit 1; fi; ' +
  'if [ "$want" != "$got" ]; then ' +
  'echo "netdrvrepo: the packed archive does not match the stage — dropping ' + netdrvrepo_tar + '" >&2; ' +
  'rm -f "' + netdrvrepo_tar + '"; exit 1; fi; ' +
  'echo "netdrvrepo: wrote netdrvrepo.tar.zst ($count module(s))"; ')

run_target('netdrvrepo',
  command: [bash, '-c', _script_netdrv])
