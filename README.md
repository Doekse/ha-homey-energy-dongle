# Home Assistant Custom Integration: Homey Energy Dongle

[![GitHub Release][releases-shield]][releases]
[![License][license-shield]](LICENSE)
![Requires Home Assistant 2026.12 or newer][ha-shield]
![Connection: local push][iot-shield]

<!-- ha-marketplace:exclude-start -->
[![Tests][tests-shield]][tests]
[![Hassfest][hassfest-shield]][hassfest]
[![HACS validation][hacs-shield]][hacs]
<!-- ha-marketplace:exclude-end -->

![Homey Energy Dongle and the Homey app Energy screens](images/homey-energy-dongle.png)

## About

This custom integration shows the data of your smart meter in Home Assistant. Plug the [Homey Energy Dongle][dongle] into the P1 port of your smart meter, and Home Assistant receives your energy usage in real time over your local network. No cloud needed.

You can see how much electricity you use and return to the grid, the voltage, current, and power of each phase, and the readings of your gas, water, or heat meter when it's connected to your smart meter. All of it works with the [Energy dashboard][energy-dashboard].

The Homey Energy Dongle is developed by [Athom B.V.](https://homey.app).

## Supported devices

The Homey Energy Dongle works with digital smart meters that have a P1 port. P1 is the name of a port on most smart meters in Europe. It looks like an old telephone connector (RJ12). If your meter mentions "DSMR" or "ESMR", it's supported. Check [Compatibility of the Homey Energy Dongle](https://support.homey.app/hc/en-us/articles/17233328965916-Compatibility-of-the-Homey-Energy-Dongle) for the list of tested meters.

Home Assistant reads these DSMR versions, and detects the version of most meters automatically:

- **5**: The Netherlands
- **5B**: Belgium
- **5L**: Luxembourg
- **5S**: Sweden
- **5EONHU**: Hungary (E.ON)
- **Q3D**: Austria
- **4** and **2.2**: Older Dutch meters

### Unsupported devices

- Analog meters
- Smart meters with a port labeled "RS485", "Modbus", or "M-Bus", even when it uses an RJ12 connector
- Smart meters with a HAN port that uses a larger RJ45 connector
- Smart meters that send encrypted data, see [Known limitations](#known-limitations)

<!-- ha-marketplace:exclude-start -->
## Installation

1. Click the Home Assistant My button below to open the integration in the Marketplace of your Home Assistant instance.

   [![Open your Home Assistant instance and show this integration in the Marketplace.][marketplace-badge]][marketplace]

   **Note**: If the integration doesn't show up, go to **Settings** > **Marketplace**, select **Add from link** in the upper-right corner, enter `Doekse/ha-homey-energy-dongle`, and select **Add**. Adding a repository by link requires a GitHub connection, which the Marketplace sets up for you.

2. Select **Install**, check the version, and select **Install** again.
3. Restart Home Assistant if a repair under **Settings** > **System** > **Repairs** asks you to.
<!-- ha-marketplace:exclude-end -->

## Prerequisites

1. Set up the Homey Energy Dongle in the Homey app. If you don't have a Homey, you can create a free Homey Cloud account. Follow [Set up your Homey Energy Dongle](https://support.homey.app/hc/en-us/articles/18381162503324-Set-up-your-Homey-Energy-Dongle).
2. In the Homey app, open the settings of the Homey Energy Dongle, go to **Advanced Settings**, and set **Local API** to **Enabled**.
3. If Home Assistant doesn't discover the Homey Energy Dongle, write down the IP address shown in **Advanced Settings**.

## Configuration

After you install the integration, add it to Home Assistant:

[![Open your Home Assistant instance and start setting up a new integration.][config-flow-badge]][config-flow]

Home Assistant discovers the Homey Energy Dongle on your network. Go to **Settings** > **Devices & services**, and select **Configure** on the discovered device. To add it by hand, select **Add integration**, search for **Homey Energy Dongle**, and fill in:

| Option | Description |
| --- | --- |
| Host | The IP address of the Homey Energy Dongle, for example `192.168.1.100`. You can find it in the Homey app under the device settings, in **Advanced Settings**. You don't need it when Home Assistant discovers the dongle. |
| DSMR version | The telegram format of your smart meter, for example **DSMR 5** for the Netherlands or **DSMR 5B (Belgium, Fluvius)** for Belgium. Home Assistant only asks for it when it can't detect the version. See [Supported devices](#supported-devices). |

## Supported functionality

Home Assistant only adds sensors for the data your smart meter sends. When new data shows up later, like a gas meter that was just connected, Home Assistant adds its sensors automatically.

### Electricity meter

- **Power**: Your net power usage in W. Positive when you use power from the grid, negative when you return power to the grid.
- **Power (phase 1, 2, 3)**: Your net power usage per phase in W.
- **Voltage (phase 1, 2, 3)**: The voltage per phase.
- **Current (phase 1, 2, 3)**: The current per phase.
- **Total energy imported**: All energy you used from the grid, in kWh.
- **Total energy exported**: All energy you returned to the grid, in kWh.
- **Total energy imported (high tariff)** and **(low tariff)**: The energy you used per tariff. Meters with more than two tariffs show **Total energy imported (tariff 1–4)** instead.
- **Total energy exported (high tariff)** and **(low tariff)**: The energy you returned per tariff. Meters with more than two tariffs show **Total energy exported (tariff 1–4)** instead.
- **Active tariff**: Whether the high or low tariff is active.
- **Current average demand** and **Maximum demand this month**: Your average power over the current 15 minutes, and the highest average this month. Only Belgian meters send these, for the capacity tariff.

These diagnostic sensors are disabled by default:

- **Telegram timestamp**
- **Long power failures** and **Short power failures**
- **Voltage sags (phase 1, 2, 3)** and **Voltage swells (phase 1, 2, 3)**

### Gas, water, and heat meters

When a gas, water, or heat meter is connected to your smart meter, Home Assistant adds it as a separate device with a **Meter reading** sensor. Some gas meters report energy instead of volume. Their **Meter reading** shows energy.

## Energy dashboard

1. Go to **Settings** > **Dashboards** > **Energy**.
2. Under **Electricity grid**, add **Total energy imported** as grid consumption and **Total energy exported** as return to grid.
3. Under **Gas consumption** or **Water consumption**, add the **Meter reading** sensor of your gas or water meter.

## Data updates

The Homey Energy Dongle pushes new data to Home Assistant as soon as your smart meter sends it. DSMR 5 meters send data every second, DSMR 4 meters every 10 seconds.

When Home Assistant receives no data for 60 seconds, the sensors become unavailable. Home Assistant then tries to reconnect every 30 seconds.

## Known limitations

- The Homey Energy Dongle allows two Local API connections at the same time. Home Assistant uses one of them.
- The Local API has no password. Anyone on your local network can read your smart meter data.
- Home Assistant can't read encrypted smart meter data. Some energy providers in Austria, Luxembourg, and Sweden encrypt the data of your smart meter.
- When the IP address of the Homey Energy Dongle changes, Home Assistant updates it when it discovers the dongle again. If you added the dongle by IP address and Home Assistant never discovered it, change the IP address yourself with **Reconfigure**, see Troubleshooting.
- Home Assistant doesn't remove gas, water, or heat meters that are disconnected from your smart meter, because wireless meters can be out of reach for a while. To remove one, go to **Settings** > **Devices & services**, select **Homey Energy Dongle**, open the device, and select **Delete**.

## Troubleshooting

<details>
<summary><strong>The Local API is disabled</strong></summary>

Home Assistant shows a repair issue, and the sensors become unavailable. In the Homey app, go to the device settings of the Homey Energy Dongle, then **Advanced Settings**, and set **Local API** to **Enabled**. Home Assistant reconnects automatically.

</details>

<details>
<summary><strong>Too many connections</strong></summary>

The Homey Energy Dongle allows two Local API connections. Home Assistant shows a repair issue when both are in use. Close the other app or integration that is connected to the Homey Energy Dongle. Home Assistant reconnects automatically.

</details>

<details>
<summary><strong>Home Assistant doesn't receive any data</strong></summary>

In Belgium, Denmark, Sweden, and Switzerland, some smart meters have a P1 port that your energy provider needs to activate. Until then, the Homey Energy Dongle receives no data. Ask your energy provider to activate the P1 port. Most providers let you request this through their customer portal or by email.

</details>

<details>
<summary><strong>The sensors become unavailable often</strong></summary>

Some smart meters don't supply enough power to the Homey Energy Dongle. This is common with DSMR 4 and DSMR 2 meters. Connect the supplied USB-C cable to the Homey Energy Dongle and to a power source.

</details>

<details>
<summary><strong>Wrong or missing values</strong></summary>

When the active tariff is swapped, or sensors are missing, you may have selected the wrong DSMR version. To change it:

1. Go to **Settings** > **Devices & services**.
2. Select **Homey Energy Dongle**.
3. Next to the entry, select the three dots menu, then select **Reconfigure**.
4. Select the right **DSMR version**.

</details>

<details>
<summary><strong>The IP address of the Homey Energy Dongle changed</strong></summary>

Home Assistant updates the IP address automatically when it discovers the Homey Energy Dongle again. You can also change it with **Reconfigure**, in the same way as for a wrong DSMR version. To prevent this, give the Homey Energy Dongle a fixed IP address in your router.

</details>

## Removing the integration

1. Go to **Settings** > **Devices & services**, select **Homey Energy Dongle**, open the three dots menu next to the entry, and select **Delete**.
2. To remove the integration files too, go to **Settings** > **Marketplace**, open **Homey Energy Dongle**, select the three dots menu, and select **Uninstall**.
3. Restart Home Assistant if a repair asks you to.

When no other app uses the Local API, you can set **Local API** to **Disabled** in the Homey app. This disconnects all Local API connections.

## Support

Got questions?

You have several options to get them answered:

- The Homey [Community Forum][forum]
- The Homey [Community Slack][slack]

You can also [open an issue here][issue] on GitHub. Add the diagnostics of the integration: go to **Settings** > **Devices & services**, select **Homey Energy Dongle**, then select the three dots menu and select **Download diagnostics**. Include your Home Assistant version and the brand and model of your smart meter.

## Authors & contributors

The original setup of this repository is by [Doekse][doekse].

For a full list of all authors and contributors, check [the contributor's page][contributors].

## License

MIT License, see [LICENSE](LICENSE).

<!-- ha-marketplace:exclude-start -->
## Development

```sh
uv venv --python 3.14+gil
uv pip install -r requirements_test.txt
.venv/bin/python -m pytest
```

The `+gil` selects the standard Python build, because Home Assistant's dependencies don't install on the free-threaded build yet.
<!-- ha-marketplace:exclude-end -->

[config-flow-badge]: https://my.home-assistant.io/badges/config_flow_start.svg
[config-flow]: https://my.home-assistant.io/redirect/config_flow_start/?domain=homey_energy_dongle
[contributors]: https://github.com/Doekse/ha-homey-energy-dongle/graphs/contributors
[doekse]: https://github.com/Doekse
[dongle]: https://homey.app/energy-dongle/
[energy-dashboard]: https://www.home-assistant.io/home-energy-management/
[forum]: https://community.homey.app
[ha-shield]: https://img.shields.io/badge/Home%20Assistant-2026.12%2B-blue.svg
[hacs-shield]: https://github.com/Doekse/ha-homey-energy-dongle/actions/workflows/hacs.yaml/badge.svg
[hacs]: https://github.com/Doekse/ha-homey-energy-dongle/actions/workflows/hacs.yaml
[hassfest-shield]: https://github.com/Doekse/ha-homey-energy-dongle/actions/workflows/hassfest.yaml/badge.svg
[hassfest]: https://github.com/Doekse/ha-homey-energy-dongle/actions/workflows/hassfest.yaml
[iot-shield]: https://img.shields.io/badge/connection-local%20push-green.svg
[issue]: https://github.com/Doekse/ha-homey-energy-dongle/issues
[license-shield]: https://img.shields.io/github/license/Doekse/ha-homey-energy-dongle.svg
[marketplace-badge]: https://my.home-assistant.io/badges/marketplace_repository.svg
[marketplace]: https://my.home-assistant.io/redirect/marketplace_repository/?owner=Doekse&repository=ha-homey-energy-dongle&category=integration
[releases-shield]: https://img.shields.io/github/release/Doekse/ha-homey-energy-dongle.svg
[releases]: https://github.com/Doekse/ha-homey-energy-dongle/releases
[slack]: https://slack.athom.com
[tests-shield]: https://github.com/Doekse/ha-homey-energy-dongle/actions/workflows/tests.yaml/badge.svg
[tests]: https://github.com/Doekse/ha-homey-energy-dongle/actions/workflows/tests.yaml
