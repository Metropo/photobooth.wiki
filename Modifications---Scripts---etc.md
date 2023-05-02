### Enable Firefox touch scrolling
add `MOZ_USE_XINPUT2 DEFAULT=1` to `/etc/security/pam_env.conf`

### Disable touch zoom

In `about:config` change `apz.max_zoom` & apz.min_zoom to `1.0`

### Disable Firefox webcam warning
go to `about:config` and look for the key `privacy.webrtc.legacyGlobalIndicator`, and set it to `false`.