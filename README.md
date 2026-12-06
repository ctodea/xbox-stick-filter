# xbox-stick-filter
Removes the left-stick snap-back of Xbox (Elite Series 2) controllers on Linux by filtering it through a uinput clone, while letting deliberate fast reversals through.
Install: `sudo install -m755 xbox-stick-filter /usr/local/bin/ && sudo install -m644 xbox-stick-filter.service /etc/systemd/system/ && sudo systemctl enable --now xbox-stick-filter` (needs `python-evdev`, `acl`).
