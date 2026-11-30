A driver reads one kind of access point. It is one module in
`src/wifi_ap_associations/` with one class, registered under a `TYPE` string that
programs (and Home Assistant configurations) store. Drivers are independent: a new or
experimental one can ship without touching the others.

## Start from a report

Build from the access point's real output, not from documentation alone. The owner
collects a report, in Home Assistant (Collect access point report) or with
`wifi-ap-collect`, which runs read-only commands or SNMP walks and redacts MACs,
addresses and secrets. The report shows the commands or tables, their exact layout and
how the device answers errors. It becomes the test fixture: copy the relevant output to
`tests/fixtures/<model>-<firmware>.txt`, fill masked digits back in with ones of the same
length (`xx` to `00`) so column positions stay true, and say where it came from at the
top. If the redaction shortened something (an IPv4 address in a fixed-width table),
say so: parse such a table by pattern rather than by column position.

## The class

```python
from wifi_ap_associations import (
    AccessPointAuthError, AccessPointDriver, AccessPointError, AccessPointInfo,
    AssociatedClient, DriverField, PollResult, normalize_mac, register,
)


@register
class ExampleSsh(AccessPointDriver):
    TYPE = "example_ssh"          # stored in configurations: never change it
    NAME = "Example AP (SSH)"     # shown in the type list
    MANUFACTURER = "Example"
    SIGNAL_UNIT = "dBm"           # scale of AssociatedClient.signal: "dBm" or "%"
    EXPERIMENTAL = True           # until confirmed on real hardware
    REPORTS = frozenset({"name", "model", "firmware", "uptime_seconds"})
    FIELDS = (
        DriverField("host"),
        DriverField("port", default=22),
        DriverField("username", default="admin"),
        DriverField("password", secret=True),
    )

    async def async_get_associated_clients(self) -> list[AssociatedClient]:
        return (await self.async_poll()).clients

    async def async_poll(self) -> PollResult:
        ...  # one session: clients plus AccessPointInfo
```

Import the module at the bottom of the package's `__init__.py`, next to the others.

### Class attributes

| Attribute | Meaning |
|---|---|
| `TYPE` | Stable identifier, stored in configurations. Never change it once released. |
| `NAME`, `MANUFACTURER` | Shown when choosing the type and on the device. |
| `FIELDS` | The settings, in the order they are asked for (see below). |
| `SIGNAL_UNIT` | `"dBm"` (e.g. -67) or `"%"` (0-100). |
| `REPORTS` | The `AccessPointInfo` fields the driver can fill. Sensors for the others aren't created, so an AP doesn't show sensors that are always unknown. Default: all. |
| `CLIENT_DETAILS` | Which of a client's `band` and `signal` the driver fills in (default: both). A driver whose AP lists only MACs sets `frozenset()`, and per-band counts and signal sensors aren't created for its APs. |
| `EXPERIMENTAL` | Shown as experimental in the type list. Drop it once a tester confirms the driver. |
| `UNIQUE_FIELD` | The setting that names the AP within its type (default `host`); also the field a bad value is reported on. |
| `IDENTITY_FIELDS` | The settings that together identify one physical AP across all types (default: `UNIQUE_FIELD` alone). `identity(config)` compares them, case-insensitive. Controller drivers use `("host", "ap_name")`: two controllers may each have an `AP01`, while one AP added through two drivers is a duplicate. |
| `POLL_TIMEOUT` | Seconds for one poll, login included (default 45). Home Assistant polls every 60 s. |
| `WATCHES`, `async_watch(on_change)`, `watch_key()` | Instant arrivals: the driver keeps the device's change feed open and calls `on_change()` when the clients may have changed, so the program polls at once. Runs until cancelled, raises `AccessPointError` when the feed ends (the caller retries later). Nothing in the event is trusted. Drivers with equal `watch_key()` share one watch (default: one per AP). MikroTik uses `print follow-only`. |
| `BLOCKING_IMPORTS` | Modules the driver imports on its first poll that load files from disk (`pysnmp...`). Programs with an event loop import them in a worker thread first. |
| `OWN_DEVICE`, `device_mac()` | `OWN_DEVICE = False` for an AP another integration already registers as a device; `device_mac()` returns its MAC so that device's area is used. |
| `MAC_FIELDS` | Settings holding a MAC address (e.g. `("ap_mac",)`): `identity()` compares them normalized, so the same AP written with dashes or colons is one AP. |
| `LISTS_ACCESS_POINTS`, `async_list_access_points(config)` | For controller drivers: list the controller's access points as `(value, label)` for the access point setting (`UNIQUE_FIELD`), given the other settings; Home Assistant's form then offers them as a list. |
| `RESTARTS`, `async_restart()` | Reboot the AP (in Home Assistant, a Restart button on its device). Return once the AP took the command, and raise `AccessPointError` if it didn't: check that it actually goes down, because an AP can accept a reboot and ignore it (a DAP's console `reboot` and SNMP restart object both do). Only with a tester who has pressed it on real hardware. D-Link (`dlink_dap_web`) and OpenWrt are the examples. |
| `async_close()` | Release what the driver keeps open between polls (e.g. a controller session, see `http_controller`). Programs call it when they stop using the driver. A driver logs in itself: Home Assistant doesn't let a custom integration borrow another integration's session. |

### Settings: `DriverField`

```python
DriverField(key, secret=False, default=None, optional=False, choices=None)
```

- `secret`: a password, key or community. Never logged; kept when left empty while
  editing in Home Assistant.
- `default`: an `int` default shows as a number box (ports).
- `optional`: may be left empty, e.g. SNMP's community (v2c) and user (v3). The driver
  checks the combination and raises `AccessPointAuthError` if what it needs is missing.
- `choices`: the only accepted values, shown as a list (e.g. SNMPv3 algorithms). When
  credentials of several kinds are possible, add a choice that says which to use (the
  SNMP driver's `snmp_version`), so switching needs no clearing of the other fields.

New setting keys need labels in the integration's `strings.json` and
`translations/en.json` (data and data_description of the `details` and `reconfigure`
steps, and `selector` options for choices). A test there fails if one is missing.

## Rules for results

Presence is decided from these lists, so a wrong empty list sends people away. Hence:

- **Raise rather than return a partial list.** A table that can't be read, an answer cut
  off (fewer rows than the device announces), an AP that isn't up, a command the device
  refuses: raise `AccessPointError`. The AP then shows as unavailable and its clients age
  out over the grace period instead of leaving at once.
- **`AccessPointAuthError`** only for rejected credentials (the user sees "check the
  username or password"); `AccessPointError` for everything else.
- **Only associated clients.** Leave out clients still joining or authenticating (Cisco
  states other than `Run`, OpenWrt stations not `authorized`, MikroTik without the `A`
  flag).
- **Treat every reply as untrusted.** Return `None` for a value you can't parse (signal
  out of range, an error text where a name should be) rather than passing it through.
- **MACs** upper case with colons: `normalize_mac()`.
- **Extras never break presence.** Signal, connected time and device details are nice to
  have: if reading them fails, leave them `None` and still return the clients.
- **Carried values expire.** A value kept from an earlier read (a signal a read missed,
  a detail read in turns) is stored as a `cisco_wlc.ClientReading` with the time it was
  measured and the AP it was measured on. It applies only on that AP and only for a
  limited time, its connected time grows by its age, and a fresh measurement always
  replaces it. Never copy a value that was itself carried: an old reading would then
  look current for as long as the client stays.

## Controllers: many APs, one read

When a controller lists the clients of all its APs (Cisco 9800, UniFi, Omada), each AP is still
one configured access point, with the controller's address and login plus the AP's name.
Home Assistant polls all APs at the same moment, so read the controller once for all of
them: `cisco_wlc.SharedReads` runs one read per controller (keyed by its address and
credentials), lets the other APs join it, reuses a success for a few seconds, shares a
failure only with polls already waiting, and stops a read after its timeout. Its
`last(key)` keeps the previous read for a few minutes, for data carried from one read
to the next: the Cisco SSH driver's client details, read in turns a few per poll, and
the Cisco SNMP driver's last measured signal for a client a read misses
(`ControllerData.readings`). The
controller model (`ControllerData`, `poll_result()`) is shared by both Cisco drivers, so
SSH and SNMP give the same results.

## Testing

- **Parsing** against the fixture: client counts per AP, bands, SSIDs, the states that
  are skipped, and odd answers (error replies, cut-off tables, unknown values).
- **The session** with fakes: SSH drivers monkeypatch `asyncssh.connect` with a fake
  console or connection answering from the fixture (see `test_cisco_wlc.py`,
  `test_mikrotik.py`). Check the commands sent, that APs share one login, and that a
  console that never answers ends with an `AccessPointError`, not a hang.
- **SNMP** against the real pysnmp: `test_cisco_wlc_snmp.py` starts a local SNMP agent
  on 127.0.0.1 serving the fixture's columns, with a v2c community and a v3 user, and
  polls it with the real driver.
- **Timing** with a fake clock where it matters (budgets, timeouts), not wall-clock
  sleeps.

```
pip install -e . pytest ruff
ruff check --select E9,F src tests
python -m pytest
```

CI runs the same on Python 3.12, 3.13 and 3.14. Then try it on the device with
`wifi-ap-probe --type <TYPE> --host ...`, or ask the reporter to.

## Releasing

1. Set `__version__` in `src/wifi_ap_associations/__init__.py` and add a
   `## <version>` section to `CHANGELOG.md`; update the README's table of supported
   access points.
2. Push to `main`. If that version has no tag yet, the publish workflow runs the tests,
   uploads to PyPI, tags `v<version>` and creates a GitHub release from the changelog
   section. Pushes that don't change the version only run the tests.
3. In the integration: raise `wifi-ap-associations==<version>` in `manifest.json`, add
   labels for new settings, release a beta, and push it only after the library is on
   PyPI (its tests install the pinned version).
