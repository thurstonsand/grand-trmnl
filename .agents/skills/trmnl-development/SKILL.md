---
name: trmnl-development
description: Use before changing Parcel Liquid markup or e-paper layouts. Consult TRMNL’s Framework guide and canonical examples, then verify the result with the device-sized PNG recipes in Parcel’s DEV.md. Also use when creating a TRMNL plugin or inspecting hosted plugins, devices, or playlists.
---

# TRMNL development

Use the **Executor TRMNL** MCP connection for Framework guidance and live inspection. Discover the `trmnl` app's operations and select the linked account for the plugin you're working on. Use the template guide and canonical examples before editing markup. Keep credentials and private merge variables out of replies and captures.

Edit the source in this repo. Use `trmnlp` and the target plugin's `DEV.md` to preview fixtures and inspect device-sized PNGs. Deploy the reviewed source with `trmnlp` only with explicit approval.

After a deploy, use Executor to check hosted screenshots and logs. Inspect merge variables to diagnose unexpected data, and get explicit approval before refreshing live data. For a device check, confirm the playlist item and check-in time, then use `current_screen` to inspect the served image. A hosted preview and a served image do not verify what the physical panel displayed.

For a new plugin, follow [Create a plugin](references/create-plugin.md).
