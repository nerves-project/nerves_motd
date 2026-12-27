<!--
  SPDX-FileCopyrightText: 2021 Frank Hunleth
  SPDX-FileCopyrightText: 2021 Masatoshi Nishiguchi
  SPDX-FileCopyrightText: 2023 Jon Carstens
  SPDX-License-Identifier: CC-BY-4.0
-->

# nerves_motd

[![Hex version](https://img.shields.io/hexpm/v/nerves_motd.svg "Hex version")](https://hex.pm/packages/nerves_motd)
[![API docs](https://img.shields.io/hexpm/v/nerves_motd.svg?label=hexdocs "API docs")](https://nerves-motd.hexdocs.pm/NervesMOTD.html)
[![Nerves compatibility](https://compatibility.nerves-project.org/badge/nerves_motd.svg)](https://compatibility.nerves-project.org/packages/nerves_motd)
[![CircleCI](https://dl.circleci.com/status-badge/img/gh/nerves-project/nerves_motd/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/nerves-project/nerves_motd/tree/main)
[![REUSE status](https://api.reuse.software/badge/github.com/nerves-project/nerves_motd)](https://api.reuse.software/info/github.com/nerves-project/nerves_motd)

`nerves_motd` prints a ["message of the
day"](https://en.wikipedia.org/wiki/Motd_(Unix)) on Nerves devices.

![](https://github.com/user-attachments/assets/ea33518b-ca93-4ca8-bb08-6beb93c5322f)

## Usage

The primary function is `NervesMOTD.print()` which prints the base layout based
on the template below:

```
<LOGO>
<APP_NAME> <APP_VERSION> (<FW_UUID>) <PLATFORM> <TARGET>
  Serial       : <SERIAL_NUMBER>
  Uptime       : 18.296 seconds
  Clock        : 2023-05-18 00:05:20 JST <synchronization state>

  Firmware     : <VALIDITY> (<A|B>)      Applications : <N> started (<not started applications>)
  Memory usage : 74 MB (15%)             Part usage   : 210 MB (14%)
  Hostname     : <HOSTNAME>              Load average : 0.05 0.14 0.15

  <IFNAME>     : <IPV6>, <IPV4>
  <EXTRA_ROWS>
```

To have `NervesMOTD` print automatically when first accessing a device, add
`NervesMOTD.print()` to your `iex.exs` file (typically in
`rootfs_overlay/etc/iex.exs`)

### Customization

`NervesMOTD.print/1` supports a few options for customizing the base layout:

- `:logo` - Change the logo displayed. Defaults to the Nerves logo. Set to `""` to
  prevent any logo from being displayed
- `:nerves_logo_scheme` - Defaults to `:daily`. Set to `:nerves` for the normal
  blue
- `:extra_rows` - a list of custom rows or a callback for returning rows to be
  appended to the end of the layout. The callback can be a 0-arity function
  reference or MFArgs tuple.

For convenience, `NervesMOTD.print/1` options may be stored in the application
environment in your `config.exs` to be used whenever `NervesMOTD.print/0` is
called:

```elixir
config :nerves_motd,
  logo: """
  Custom logo
  """,
  extra_rows: [
    [{"Label", "value"}, {"Label2", "value2"}],
    [{"Long label", "Lots of text"}]
  ]
```

## Installation

Install by adding `:nerves_motd` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [
    {:nerves_motd, "~> 0.1.0"}
  ]
end
```

### Igniter

You can also install it using [Igniter](https://igniter.hexdocs.pm/):

```sh
mix igniter.install nerves_motd
```

This adds the dependency and appends `NervesMOTD.print()` to
`rootfs_overlay/etc/iex.exs`, creating the file if needed. Nothing is changed if
the file already calls `NervesMOTD.print/1`. Options:

- `--file` or `-f` - path to the `iex.exs` file to update. Defaults to `rootfs_overlay/etc/iex.exs`

For details, see [API
reference](https://nerves-motd.hexdocs.pm/api-reference.html).

## License

All original source code in this project is licensed under Apache-2.0.

Additionally, this project follows the [REUSE
recommendations](https://reuse.software) and labels so that licensing and
copyright are clear at the file level.
