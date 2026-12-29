systemd_user_unit_dir = get_option('systemduserunitdir')
if systemd_user_unit_dir != 'no'
    if systemd_user_unit_dir == ''
        systemd_user_unit_dir = dependency('systemd').get_variable('systemduserunitdir', pkgconfig_define: ['prefix', prefix])
    endif

    unit_config = configuration_data()
    unit_config.set('bindir', bindir)
    configure_file(
        input: 'org.orbylis.audionetwork.service.in',
        output: 'org.orbylis.audionetwork.service',
        configuration: unit_config,
        install_dir: systemd_user_unit_dir
    )

    configure_file(
        input: 'org.orbylis.AudioNetwork1.service.in',
        output: 'org.orbylis.AudioNetwork1.service',
        configuration: unit_config,
        install_dir: datadir / 'dbus-1' / 'services'
    )
endif

install_data('org.orbylis.audionetwork.gschema.xml', 'org.orbylis.audioenhance.gschema.xml',
             install_dir: datadir / 'glib-2.0' / 'schemas')
gnome.post_install(glib_compile_schemas: true)
