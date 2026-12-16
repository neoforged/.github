# Minecraft 26.4 -> 26.4.1 Mod Migration Primer

This is a high level, non-exhaustive overview on how to migrate your mod from 26.4 to 26.4.1. This does not look at any specific mod loader, just the changes to the vanilla classes. All provided names use the official mojang mappings. You can find the [changelog here](./changelog.md).

This primer is licensed under the [Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/), so feel free to use it as a reference and leave a link so that other readers can consume the primer.

If there's any incorrect or missing information, please file an issue on this repository or ping @ChampionAsh5357 in the Neoforged Discord server.

## Source Changes

The following is a non-exhaustive changelog of the differences from 26.4 to 26.4.1.

- `com.mojang.renderpearl.api.device.GpuDebugOptions` no longer takes in the `boolean` for whether to add debug labels
- `com.mojang.renderpearl.backend.opengl.GlDebugLabel#create` no longer takes in the `boolean` for whether debug labels should be used
    - They are now added as long as the capability is supported
- `com.mojang.renderpearl.backend.vulkan`
    - `VulkanDebug`
        - `create` no longer takes in the `boolean` for whether debug labels should be used
            - They are now added as long as the extension is supported
        - `getLastDebugMessages` - Gets the last debug messages written by the backend, if supported.
        - `$Enabled` no longer takes in the `boolean` for whether to capture debug messages
    - `VulkanInstance` no longer takes in the `boolean` for whether to add debug labels
- `net.minecraft.client.Camera#MAX_FOV` - The maximum value the field-of-view can be calculated as.
- `net.minecraft.client.main.GameConfig` no longer takes in the `boolean` for whether to render debug labels
- `net.minecraft.network.protocol.common.custom`
    - `ModListPayload#MAX_MOD_ID_SIZE` - The maximum, stringified length of the mod identifier key for the payload.
    - `PropertyMap`
        - `MAX_PROPERTY_ID_SIZE` - The maximum, stringified length of the property identifier key for the payload.
        - `MAX_PROPERTY_VALUE_SIZE` - The maximum length of the string value for the payload.
- `net.minecraft.network.protocol.game.ServerboundSetGameRulePacket`
    - `STREAM_CODEC` now writes to / reads from a `RegistryFriendlyByteBuf` instead of a `ByteBuf`
    - `$Entry` now takes in a `Holder`-wrapped `GameRule` instead of its `ResourceKey`
- `net.minecraft.resources.Identifier#streamCodec` - A network codec for an `Identifier` with a maximum, stringified length.
