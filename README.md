# FiestaFlightGuard

Paper plugin that blocks flight in Survival while keeping Creative flight
enabled. If a Survival player is already airborne, it gives them slow falling
before removing flight. Spectator movement and Elytra use are unchanged.

Build with Java 21 or newer by setting `PLUGIN_API_CLASSPATH` to Paper's API
and dependency JARs, then running `./build.sh`. The output is
`build/plugin.jar`.
