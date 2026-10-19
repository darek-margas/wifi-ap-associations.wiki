**wifi-ap-associations** asks a Wi-Fi access point which clients are associated to it
right now (MAC, SSID, band, signal, connected time) and what it reports about itself.
It is the library behind the Home Assistant integration
[Wi-Fi Association Presence](https://github.com/darek-margas/wifi-association-presence),
with no Home Assistant imports, so any asyncio program can use it.

The [README](https://github.com/darek-margas/wifi-ap-associations#readme) covers the
supported access points, installation, the Python API and the command-line tools
(`wifi-ap-probe`, `wifi-ap-collect`). This wiki is for contributors.

It also holds the integration's presence rules (`presence`, `coverage`, `tracker`), so a
program without Home Assistant decides home and away the same way; the README's
*Presence across polls* section shows how.

## Pages

- [Writing a driver](Writing-a-driver): the driver interface, controller drivers,
  testing against real output, and releasing.

## Elsewhere

- [Changelog](https://github.com/darek-margas/wifi-ap-associations/blob/main/CHANGELOG.md)
- [PyPI](https://pypi.org/project/wifi-ap-associations/)
- The integration's wiki, for users:
  [Cisco Catalyst 9800](https://github.com/darek-margas/wifi-association-presence/wiki/Cisco-Catalyst-9800),
  [Troubleshooting](https://github.com/darek-margas/wifi-association-presence/wiki/Troubleshooting)
- New access point models start as a
  [report](https://github.com/darek-margas/wifi-association-presence#help-add-your-access-point)
  in an issue of the integration.
- [Discussions](https://github.com/darek-margas/wifi-association-presence/discussions) of the integration, one per type of access point: what is being
  built and what needs testing.
