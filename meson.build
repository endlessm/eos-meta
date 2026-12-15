project('eos-meta')

if get_option('check-deps')
  test('check-deps',
    find_program('eos-metapackage'),
    workdir : meson.current_source_dir(),
    args : [
      '--check-deps',
    ],
    env : [
      'DH_VERBOSE=1',
    ],
    timeout : 300,
  )
endif

install_data('endless-mimeapps.list',
             install_dir : get_option('datadir') / 'applications')

subdir('eos-tech-support')
