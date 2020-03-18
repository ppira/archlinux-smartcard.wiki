# Configuring smartcard login on ArchLinux

## sssd

/etc/sssd/sssd.conf:

    [sssd]
    domains=files
    config_file_version=2
    services=nss,pam
    certificate_verification=no_verification
    debug_level=6
    
    [pam]
    pam_cert-auth=True
    pam_p11_allowed_services=+lightdm
    debug_level=6
    
    [domain/files]
    id_provider=files
    debug_level=6
    
    [certmap/files/local_user_name]
    matchrule=({subject_principal.short_name})
    debug_level=6`

## pam
