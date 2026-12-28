# Create a TRMNL plugin

1. Use the Executor TRMNL recipe search and markup tools to find examples, then consult the Framework guide for the layout. Run `mise x -- bundle exec trmnlp init plugins/<name> --skip-git` from the repo root. Build and render the affected views locally before deploying.
2. With explicit approval to create the hosted plugin, run `mise x -- bundle exec trmnlp push -d plugins/<name>`. The first push creates the plugin and writes the returned settings to `src/settings.yml`. Verify that `id:` matches the plugin in the dashboard URL and keep it in source control. If it is missing, recover it from the dashboard before pushing again; a push without an ID creates another plugin.
3. In the new plugin's TRMNL settings, open **Advanced → MCP API Key** and generate a key. Enter it directly into a new plugin account on Executor's `trmnl` app. Add that account to **Runs as** on the `grand-trmnl` connection. Keep the key out of the repo and conversation.
4. Select the new linked plugin in Executor. Verify that its merge variables contain the expected data, inspect a hosted screenshot, and check the logs for errors. Ask before refreshing live data.
5. With approval to change the device playlist, add the plugin to the intended playlist in the TRMNL dashboard. After the device checks in, verify the playlist item and served screen separately from the hosted preview.
