# Configuring local smartcard login on ArchLinux

## Needed functionality

* Login with inserted smartcard on lightdm or gdm.
* Lock screen when card is removed or when idle for x minutes (gnome only probably).
* Unlock screen with inserted card and pin.
* Support pinpad readers (have not got it working without prompting for pin on screen also).

System authentication is done via sssd. pam_pkcs11 is obsolete according to RedHat. gdm is used for system login with pam name "gdm-smartcard". gsd-smartcard monitors the card reader(s) for card events and locks the screen when card is removed. gdm is then used for locking the screen and it will unlock the screen via the pam name "gnome-screensaver".

## Register your PKCS #11 module with the system nssdb

Make sure your PKCS #11 module is registered with p11kit by verifying that it installs a .module file in /usr/share/p11-kit/modules/.

Then add p11-kit-proxy.so as a PKCS #11 module to /etc/pki/nssdb/:

    modutil -dbdir /etc/pki/nssdb -add "p11kit PKCS #11 Module" -libfile "/usr/lib/p11-kit-proxy.so
    chmod 644 /etc/pki/nssdb/*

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
    pam_p11_allowed_services=+lightdm, +xfce4-screensaver
    debug_level=6
    
    [domain/files]
    id_provider=files
    debug_level=6
    
    [certmap/files/local_user_name]
    matchrule=({subject_principal.short_name})
    debug_level=6`

## pam

/etc/pam.d/gdm-smartcard:

    auth  required pam_sss.so  require_cert_auth

/etc/pam.d/system-auth:

    auth  required pam_sss.so  require_cert_auth

## dconf

/etc/dconf/profile/gdm:

    user-db:user
    systemd-db:gdm
    file-db:/usr/share/gdm/greeter-dconf-defaults

/etc/dconf/db/gdm.d/00-login-screen:

    [org/gnome/login-screen]
    disable-user-list=true
    enable-password-authentication=false
    enable-fingerprint-authentication=false
    enable-smartcard-authentication=true

 /etc/dconf/db/local.d/00-lock-on-sc-removal:
   
    [org/gnome/settings-daemon/peripherials/smartcard]
    removal-action='lock-screen'

/etc/dconf/db/gdm.d/locks/00-login-screen:

    /org/gnome/login-screen

/etc/dconf/db/local.d/locks/00-lock-on-sc-removal:

    /org/gnome/settings-daemon/peripherials/smartcard