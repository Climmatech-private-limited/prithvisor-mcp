# PrithVisor Weather for Claude

Ask Claude for the weather anywhere in the world. It gets forecasts from the PrithVisor Weather API by ClimMaTech:
our own AIRAVAT SANGAM and AIRAVAT LITE, with GFS, ECMWF and AI models such as GraphCast.

In Claude Code:

```
/plugin install prithvisor-weather --marketplace Climmatech-private-limited/prithvisor-mcp
```

In Claude: Customize, Plugins, Add, Add marketplace, `Climmatech-private-limited/prithvisor-mcp`, then install
PrithVisor Weather.

The plugin adds the PrithVisor Weather connector (`https://prithvisor.climmatech.com/api/mcp`) and a short guide that tells
Claude how to use it. No sign-in is needed to connect, and the first 5 forecasts in a conversation need no key. After
that you get a free non-commercial key at https://prithvisor.climmatech.com/api/free, or Claude gets it for you and you only
confirm the email.

The plugin's files are under the MIT licence; the forecasts themselves come under the API's terms.

More: https://prithvisor.climmatech.com/api/connect. Terms: https://prithvisor.climmatech.com/api/terms. Privacy:
https://prithvisor.climmatech.com/api/privacy. Help: admin@climmatech.com.
