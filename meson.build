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
