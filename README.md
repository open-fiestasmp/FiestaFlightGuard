# FiestaFlightGuard

Paper plugin source. Version in plugin metadata: 1.1.0. Requires Paper 1.21 or newer and Java 21.

The plugin removes flight in Survival, Adventure, and Creative for all players, including OPs, cancels flight-toggle attempts in those modes, and gives a player who is airborne slow falling before removing flight. Spectator movement and Elytra use are left alone.

Set PLUGIN_API_CLASSPATH to Paper's API libraries and run ./build.sh. The result is written to build/plugin.jar.

The one-tick guard clears flight another plugin grants while in a restricted mode. Privileged code can still disable or bypass the plugin.
