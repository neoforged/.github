# Minecraft 26.3 -> 26.4 Mod Migration Primer

This is a high level, non-exhaustive overview on how to migrate your mod from 26.3 to 26.4. This does not look at any specific mod loader, just the changes to the vanilla classes. All provided names use the official mojang mappings. You can find the [changelog here](./changelog.md).

This primer is licensed under the [Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/), so feel free to use it as a reference and leave a link so that other readers can consume the primer.

If there's any incorrect or missing information, please file an issue on this repository or ping @ChampionAsh5357 in the Neoforged Discord server.

Thank you to:

- @bl4ckscor3 for `BY_ID` within enums now replaced by `EnumStreamCodec#byId`
- @dinnerbone for information about `Updatable` in GUI elements
- @roguelogix for help understanding the RenderPearl API
- @j10a1n15 for typos and clarifications
- @fuzss for catching a typo
- @cassiancc for typos and clarifications
- @noobanidus for pointing out a missing link between the default Brigadier types and new serializable arguments

## Pack Changes

There are a number of user-facing changes that are part of vanilla which are not discussed below that may be relevant to modders. You can find a list of them on [Misode's version changelog](https://misode.github.io/versions/?id=26.4&tab=changelog).

## Client Registries

Vanilla has now formalized the concept of a registration system for client-only objects, similar to normal registration via `BuiltInRegistries`. The client registry keys are stored in `ClientRegistries`, while the registries themselves are in `BuiltInClientRegistries`. Currently, the registries supported are for:

| Registry | Type |
|:---:|:---:|
| `BLOCK_ENTITY_RENDERER` | `BlockEntityRendererProvider` |
| `CONDITIONAL_ITEM_MODEL_PROPERTY_TYPE` | `MapCodec<ConditionalItemModelProperty>` |
| `DEBUG_SCREEN_ENTRY` | `DebugScreenEntry` |
| `ENTITY_RENDERER` | `EntityRendererProvider` |
| `ITEM_MODEL_TYPE` | `MapCodec<ItemModel$Unbaked>` |
| `ITEM_TINT_SOURCE_TYPE` | `MapCodec<ItemTintSource>` |
| `MENU_SCREEN` | `MenuScreens$ScreenConstructor` |
| `PARTICLE_PROVIDER` | `ParticleProvider` |
| `RANGE_SELECT_ITEM_MODEL_PROPERTY_TYPE` | `MapCodec<RangeSelectItemModelProperty>` |
| `SELECT_ITEM_MODEL_PROPERTY_TYPE` | `MapCodec<SelectItemModelProperty$Type<?, ?>>` |
| `SPECIAL_MODEL_RENDERER_TYPE` | `MapCodec<SpecialModelRenderer$Unbaked<?>>` |
| `SPRITE_SOURCE_TYPE` | `MapCodec<SpriteSource>` |

They are registered using the same `Registry#register` methods.

For `BlockEntityRendererProvider`, `EntityRendererProvider`, `MenuScreens$ScreenConstructor`, and `ParticleProvider`; the associated `ResourceKey` must have an `Identifier` that matches the associate `BlockEntityType`, `EntityType`, `MenuType`, or `ParticleType`; respectively. This is how the vanilla systems know to link the common and client registry objects.

```java
// An example using `MenuType` and `MenuScreens$ScreenConstructor`

// Assume we have some `ExampleMenu` extends `AbstractContainerMenu`
// Assume we have some `ExampleScreen` extends `AbstractContainerScreen`

// The common registry object.
public static final MenuType<ExampleMenu> EXAMPLE_MENU = Registry.register(
    BuiltInRegistries.MENU,
    // The registry object name.
    Identifier.fromNamespaceAndPath("examplemod", "example_menu"),
    // Note that the constructor is currently private and must be made public.
    new MenuType<>(ExampleMenu::new, FeatureFlags.VANILLA_SET)
);

// The client registry object (in some other class).
Registry.register(
    BuiltInClientRegistries.MENU_SCREEN,
    // The registry object name must match the menu type name exactly.
    Identifier.fromNamespaceAndPath("examplemod", "example_menu"),
    ExampleScreen::new
);
```

## Death of a Static Bootstrap Registration Lookup

`BuildInRegistries#acquireBootstrapRegistrationLookup` has been completely removed as now, the static registries can be obtained in the same context as dynamic registries. This means, for cases such as adding data components to items, the registries provider (`HolderLookup$Provider`) can now be used to get any registry object by its `ResourceKey` or `TagKey`:

```java
public static final Item EXAMPLE_ITEM = new Item(
    new Item.Properties()
        .delayedComponent(
            DataComponents.REPAIRABLE,
            // Static item registry can now be accessed through
            // the context
            context -> new Repairable(context.getOrThrow(ItemTags.METAL_NUGGETS))
        )
);
```

## Texture Handles and Providers

The way textures are loaded and stored by the `TextureManager` has been rewritten. `AbstractTexture` and its subclass no longer exists. Instead, textures are generally loaded through a `TextureProvider` and then referenced through its loaded `TextureHandle`, splitting the previous implementation. The previous `AbstractTexture` subclasses have corollaries with the `TextureProvider` implementations, as storage remains quite uniform across the implementations.

`TextureProvider`s load the textures via `TextureManager$Entry#scheduleLoad` / `finishReload` and `loadCurrentTexture` through four methods.

First, `prepareState` is called to read the texture from disk, taking in the `ResourceManager` and `Identifier`, returning the loaded 'file' data represented as a generic. Vanilla typically uses `TextureContents` here as it holds the `NativeImage` along with the `TextureMetadataSection`. If any exception is thrown (e.g., no file found), then `missingState` is returned instead. The loaded 'file' data must be an `TextureProvider$IntermediaryResources`: an `UncheckedAutoCloseable` to release any resources once used.

Then, the handle is created through `createTexture`, taking in the loaded 'file' data and `Identifier`. `createTexture` returns a handle generic, which must be a `TextureHandle` subtype. Vanilla typically uses `TextureResources` as that implements the remaining two methods for releasing and dumping the texture contents. The returned `TextureHandle` exposes the `GpuTextureView` and `GpuSampler` to use in a shader. Finally, on close, or if there is already a loaded texture, the texture is released via `releaseTexture`.

To support dumping the constructed texture, a `TextureProvider` must also implement `dumpContents`, which takes in the handle generic to dump to the specified path output.

By default, textures are loaded through the `TextureProvider2d` or `ExternalTextureProvider`, which wraps around a dynamically created `TextureResources`; however, a custom texture can be set for an `Identifier` via `registerProvider`:

```java
// An example provider implementation.
// A copy of `TextureProvider2d`.
public record ExampleTextureProvider() implements TextureProvider<TextureContents, TextureResources> {

    @Override
    public TextureContents prepareState(ResourceManager resourceManager, Identifier identifier) throws IOException {
        // Loads the texture as the set generic.
        return TextureContents.load(resourceManager, identifier);
    }

    @Override
    public TextureContents missingState() {
        // The missing texture if an exception is thrown.
        return TextureContents.createMissing();
    }

    @Override
    public TextureResources createTexture(TextureContents state, Identifier identifier) {
        // Create the texture and write the image data.
        AddressMode addressMode = state.clamp() ? AddressMode.CLAMP_TO_EDGE : AddressMode.REPEAT;
        FilterMode minMag = state.blur() ? FilterMode.LINEAR : FilterMode.NEAREST;
        GpuSampler sampler = RenderSystem.getSamplerCache().getSampler(addressMode, addressMode, minMag, minMag, false);
        return TextureResources.from2dImage(identifier::toString, state.image(), sampler);
    }

    @Override
    public void dumpContents(Identifier identifier, Path outputDirectory, TextureResources texture) {
        texture.dumpContents(identifier, outputDirectory);
    }

    @Override
    public void releaseTexture(TextureResources texture) {
        texture.close();
    }
}

// In some client initialization.
Minecraft.getInstance().getTextureManager()
    .registerProvider(
        // Textures are not loaded relative to any location, so need to specify the entire path.
        // Points to: `assets/examplemod/textures/example_texture.png`
        Identifier.fromNamespaceAndPath("examplemod", "textures/example_texture.png"),
        // the provider instance.
        new ExampleTextureProvider<>()
    );
```

## Render Pass Layouts

`RenderPassLayout`s provide a pathway to allow render passes and pipelines to use a variable number of attachments (e.g., texture outputs like color and depth) and subpasses when drawing to the screen. These layouts are then passed into `CommandEncoder#createRenderPass` along with the associated `GpuTextureView` attachments, either directly or when building a custom `RenderPassDescriptor`.

`RenderPassLayout`s are built using the `builder` method, passing in the name of the layout. Within the builder, the attachments uses by the layout are provided via `$Builder#withAttachment` or `withAttachments` if multiple should be added at once, taking in the `GpuFormat` of the attachment, and returning an `$Attachment` object. A layout can have only a maximum of 64 attachments. Then a subpass is created to link the `$Attachment` through via `$Builder#withSubpass`. A subpass can specify up to four color attachments via `$Builder$Subpass#withSubpassAttachment`, one depth attachment via `withDepthAttachment` and four input attachments via `withInputAttachment`. These attachments must be defined on the main layout, and can only be used once per subpass. If a layout should only have one subpass, then `RenderPassLayout#simple` can be used, providing the `GpuFormat`s of the color and depth attachments.

```java
// Create a custom render pass layout.
public static final RenderPassLayout EXAMPLE_LAYOUT = Util.make(() -> {
    // Create the builder.
    RenderPassLayout.Builder builder = new RenderPassLayout.Builder("Example Layout");

    // Add the attachments the builder has.
    // Color attachments should have `GpuFormat#hasColorAspect` return true.
    RenderPassLayout.Builder.Attachment mainColor = builder.withAttachment(GpuFormat.RGBA8_UNORM);
    // Depth attachments should have `GpuFormat#hasDepthAspect` return true.
    RenderPassLayout.Builder.Attachment mainDepth = builder.withAttachment(GpuFormat.D32_FLOAT);

    // Subpass attachments.
    List<RenderPassLayout.Builder.Attachment> subpassColors = builder.withAttachments(GpuFormat.R8_UNORM, 2);
    RenderPassLayout.Builder.Attachment subpassDepth = builder.withAttachment(GpuFormat.D32_FLOAT);

    // Create the subpass and link the attachments.
    // The first subpass usually doesn't have any input attachments as typically the linked textures
    // are empty. Though, the first subpass can have input attachments if you want to use data from
    // a non-empty attachment.
    RenderPassLayout.Builder.Subpass firstSubpass = builder.withSubpass("First Subpass");
    firstSubpass.withColorAttachments(subpassColors);
    firstSubpass.withDepthAttachment(subpassDepth);

    // If you only have one subpass, you should write directly to your output color / depth attachment.
    // With multiple subpasses, the final subpass attachment is what's used as the output for the fragment
    // shader.
    // Typically, the final subpass only has one color and depth attachment as it is where the output
    // is written to the screen. However, that purely depends on how you set up your render pipeline.
    RenderPassLayout.Builder.Subpass outputSubpass = builder.withSubpass("Output");
    outputSubpass.withInputAttachments(subpassColors);
    outputSubpass.withInputAttachment(subpassDepth);
    outputSubpass.withColorAttachment(mainColor);
    outputSubpass.withDepthAttachment(mainDepth);

    // Build the layout once finished.
    return builder.build();
});
```

All vanilla render pass layouts are in `RenderPassLayouts`.

Using the layout requires creating a `RenderPassDescriptor` through `RenderPassDescriptor#builder`. Attachments are added through one of the `$Builder#withAttachment*` methods, following the order they are added within the layout. The attachment methods can effect whether to store the contents in the attached texture, or to load the contents into be used in the shader. Then, the `RenderPassDescriptor` is created via `build`, typically within `CommandEncoder#createRenderPass`.

```java
// Create the `RenderPassDescriptor`.
// Assume we have the following `GpuTextureView`s:
// - mainColor (GpuFormat.RGBA8_UNORM, Usage: USAGE_COPY_DST | USAGE_COPY_SRC | USAGE_TEXTURE_BINDING | USAGE_RENDER_ATTACHMENT)
// - mainDepth (GpuFormat.D32_FLOAT, Usage: USAGE_COPY_DST | USAGE_COPY_SRC | USAGE_TEXTURE_BINDING | USAGE_RENDER_ATTACHMENT)
// - subpassColors[] (GpuFormat.R8_UNORM, Usage: USAGE_COPY_DST | USAGE_COPY_SRC | USAGE_TEXTURE_BINDING | USAGE_RENDER_ATTACHMENT)
// - subpassDepth (GpuFormat.D32_FLOAT, Usage: USAGE_COPY_DST | USAGE_COPY_SRC | USAGE_TEXTURE_BINDING | USAGE_RENDER_ATTACHMENT)

// Create the builder.
RenderPassDescriptor.Builder builder = RenderPassDescriptor.builder(EXAMPLE_LAYOUT);

// Add the attachments in the order they appear in the layout.
// These methods return the `GpuTextureView` in case they are abstracted
// in some fashion (i.e., wrapped in a `ResourceHandle`).
builder.withAttachment(mainColor);
builder.withAttachment(mainDepth);

// For the subpass, we should use the attachment methods that match whether the texture
// data should be stored or loaded.
for (int i = 0; i < 2; ++i) {
    // Don't want to store the subpass colors, but we will load the clear color.
    builder.withAttachmentDontStore(subpassColors[i], LevelRenderer.ZERO_CLEAR_COLOR);
}
// Same reason for loading the clear depth.
builder.withAttachmentDontStore(subpassDepth, LevelRenderer.DEPTH_BOUNDS_CLEAR_COLOR);

// Finally build the descriptor for use in the render pass
try (RenderPass pass = RenderSystem.getDevice()
    .createCommandEncoder()
    .createRenderPass(builder.build())) {
    // Setup the pass and draw.

    // ...
}
```

Within the `RenderPass`, you must setup the uniforms and pipeline like normal before calling one of the `raw` methods. If a layout has more than one subpass, then `RenderPass#nextSubpass` should be used to navigate to the next subpass to draw. If the current subpass is event needed it can be obtained via `activeSubpass`.

The color and depth attachments are linked in the fragment shader like normal. As for input attachments, they are added through a `BindGroupLayout` as a uniform with `UniformType#INPUT_ATTACHMENT` on the `RenderPipeline`. Then, the attachment is linked to its texture view via `RenderPass#setUniform`:

```java
// Create the bind group layout used by the second pass.
public static final BindGroupLayout EXAMPLE_GROUP = BindGroupLayout.builder()
    .withUniform("SubpassColor0", UniformType.INPUT_ATTACHMENT)
    .withUniform("SubpassColor1", UniformType.INPUT_ATTACHMENT)
    .withUniform("SubpassDepth", UniformType.INPUT_ATTACHMENT)
    .build();

// Create the render pipelines.

// For the first subpass, there are no attachments.
public static final RenderPipeline EXAMPLE_SUBPASS_PIPELINE = RenderPipeline.builder()
    .withLocation(Identifier.fromNamespaceAndPath("examplemod", "core/example_subpass"))
    .withVertexShader(Identifier.fromNamespaceAndPath("examplemod", "core/example_subpass"))
    .withFragmentShader(Identifier.fromNamespaceAndPath("examplemod", "core/example_subpass"))
    .withPrimitiveTopology(PrimitiveTopology.TRIANGLES)
    // Since there are two color outputs.
    .withColorTargetStates(0, 1, () -> new ColorTargetState(Optional.empty(), 15))
    .withDepthStencilState(DepthStencilState.DEFAULT)
    .build();

// For the second subpass, we add our bind group.
public static final RenderPipeline EXAMPLE_OUTPUT_PIPELINE = RenderPipeline.builder()
    .withLocation(Identifier.fromNamespaceAndPath("examplemod", "core/example_output"))
    .withVertexShader(Identifier.fromNamespaceAndPath("examplemod", "core/example_output"))
    .withFragmentShader(Identifier.fromNamespaceAndPath("examplemod", "core/example_output"))
    .withBindGroupLayout(EXAMPLE_GROUP)
    .withPrimitiveTopology(PrimitiveTopology.TRIANGLES)
    .withColorTargetState(new ColorTargetState(Optional.empty(), 15))
    .withDepthStencilState(DepthStencilState.DEFAULT)
    .build();

// Back in our created render pass.
try (RenderPass pass = RenderSystem.getDevice()
    .createCommandEncoder()
    .createRenderPass(builder.build())) {
    // Setup the pass and draw.

    // Set uniforms based on bind group layout.
    for (int i = 0; i < 2; ++i) {
        pass.setUniform("SubpassColor" + i, subpassColors[i]);
    }
    pass.setUniform("SubpassDepth", UniformType.INPUT_ATTACHMENT);

    // Draw to the first subpass.
    pass.setPipeline(EXAMPLE_SUBPASS_PIPELINE);
    pass.draw(3, 1, 0, 0);

    // Draw to the final subpass.
    pass.nextSubpass();
    pass.setPipeline(EXAMPLE_OUTPUT_PIPELINE);
    pass.draw(3, 1, 0, 0);
}
```

In the fragment shader, color and depth attachments are associated like normal (via `out <OUTPUT_TYPE> fragColor;` and `gl_FragDepth`). If there are multiple color attachments, then `out <OUTPUT_TYPE> bins[<NUM_OF_COLOR_ATTACHMENTS>];` should be used instead of `fragColor`. For the input attachments, they are referenced as a `subpassInput` uniform. These function similarly to `sampler2D`, though instead of calling `texelFetch` to read its data, you instead call `subpassLoad`, passing in the input attachment. They are linked by their `input_attachment_index` in the layout, which matches the order within the subpass.

```glsl
// For `assets/examplemod/shaders/core/example_subpass.fsh`

#version 330
#extension GL_ARB_separate_shader_objects : require

// Input coordinate.
layout(location = 0) in vec2 texCoord;

// As the first subpass as two color outputs, we instead use `bins`.
// There are two outputs.
layout(location = 0) out uint bins[2];

void main() {
    // We can set the color outputs like normal.
    bins[0] = 255;
    bins[1] = 0;

    // Same with the depth output.
    gl_FragDepth = 0;
}

// ----------------------------------------------------------

// For `assets/examplemod/shaders/core/example_output.fsh`

#version 330
#extension GL_ARB_separate_shader_objects : require

// Input attachments.
// Order matches subpass definition.
layout(input_attachment_index = 0) uniform subpassInput SubpassColor0;
layout(input_attachment_index = 1) uniform subpassInput SubpassColor1;
layout(input_attachment_index = 2) uniform subpassInput SubpassDepth;

// Input coordinate.
layout(location = 0) in vec2 texCoord;

// The output matches the frag color.
layout(location = 0) out vec4 fragColor;

void main() {
    // Can read the subpass value via `subpassLoad`.
    uint subpassColor0 = subpassLoad(SubpassColor0);
    uint subpassColor1 = subpassLoad(SubpassColor1);

    fragColor = vec4(subpassColor0 / 255.0, subpassColor1 / 255.0, 0, 1);
    gl_FragDepth = subpassLoad(SubpassDepth);
}
```

## Color and Brightness

`QuadInstance` has changed slightly. Previously, each of the four vertices could have their own color, which would be applied as a tint calculated from a given point's distance. This has been replaced with a brightness `short` (a value between 0-255), changing the relative luminance rather than the color itself. These are set via `setBrightness` and `getBrightness`.

While a color can still be set on the quad (i.e., `setColor`, `getColor`), it acts like a global tint rather than per-vertex, and as such no longer takes in an `int` vertex parameter.

As such, any colors that previously relied on per-vertex behavior should be baked into the texture.

## Dynamic Render Pipeline Construction

Vanilla `RenderPipeline` creation has been reimagined into a more dynamic construction mechanism. As such, most of the existing `RenderPipeline`s are no longer constants, but rather obtained from the cache or constructed lazily using parameters combined with specific methods.

The major feature this change introduces is `RenderPipelines#dynamicPipeline`, which given some parameter object, constructs the `RenderPipeline`. The constructed pipeline is then cached using its parameters and string id as the key, ready to be queried again on the same input. Note that the id in this case doesn't necessarily refer to the `RenderPipeline` identifier itself, but rather a grouping that the parameters are applied to.

```java
// A parameter object.
public record ExampleParameters(boolean value) {}

// The method used to construct the render pipeline.
public static RenderPipeline example(ExampleParameters parameters) {
    return RenderPipelines.dynamicPipeline(
        // The parameters to take in, can be any object, even `null`.
        parameters,
        // The identifier of the pipeline group.
        "examplemod:example",
        // A function to construct a render pipeline from the parameters.
        // In this example, the input would the object we passed in.
        (ExampleParameters params) -> RenderPipeline.builder(IMPROVED_FOG_SNIPPET)
            .withLocation(Identifier.withNamespaceAndPath("examplemod", "example_" + Boolean.toString(params.value())))
            .build()
    );
}
```

Vanilla makes use of these methods as pipeline providers, which are functions that typically take in a nullable `OitStage` (where a non-`null` value means the pipeline supports order-independent transparency), and returns a `RenderPipeline`. The pipeline return value can sometimes be nullable depending on if the implementing system validates whether the pipeline can support OIT.

```java
// An example using `SingleQuadParticle$Layer`.
public static final SingleQuadParticle.Layer EXAMPLE_LAYER = new SingleQuadParticle.Layer(
    false,
    TextureAtlas.LOCATION_PARTICLES,
    // A function that takes in the nullable `OitStage` and returns the
    // `RenderPipeline` to use.
    (@Nullable OitStage stage) -> stage == null
        // Return our render pipeline if OIT isn't used since this example doesn't support it.
        ? example(new ExampleParameters(false))
        // Otherwise return null.
        : null
);
```

Vanilla does something similar with their pipelines, with both the parameter records and their accompanying methods available in `RenderPipelines` (e.g., `block` with `$BlockParameters`, `item` with `$ItemParameters`, etc.). For all of the dynamic pipelines vanilla uses, there are precompiled via `RenderPipelines#dynamicPipelinesToPrecompile`. This is handled through `RenderPipelineVariant` and their implementations, which are basically common parameter holders minus the nullable `OitStage`. Its main use is for precompilation, as otherwise its parameters could be added onto the passed parameter object instead, similar to `$SkyParameters`.

```java
// Creating a block pipeline.
RenderPipelines.block(new RenderPipelines.BlockParameters(BlockRenderPipelineVariant.SOLID, null));
```

How the parameters translate to the previous `RenderPipeline` constants is available in the changelog.

As for custom implementations of `RenderPipeline`, these systems may or may not be used. The only major difference are the `OitStage -> RenderPipeline` providers passed around and that most of the associated `RenderPipeline$Snippet`s have been inlined into the construction methods.

## Yeah, That's Definitely Renderable

`GuiGraphicsExtractor` now provides access to the mouse XY coordinates along with the `DeltaTracker`. As such, `Renderable` no longer takes in these parameters, instead only providing the `GuiGraphicsExtractor`. Additionally, many GUI classes that were not previously `Renderable` now implement the interface.

```java
// In some `Renderable` subtype
@Override
public void extractRenderState(GuiGraphicsExtractor graphics) {
    // The mouse coordinates.
    int mouseX = graphics.mouseX();
    int mouseY = graphics.mouseY();

    // The partial ticks (also known as 'a').
    float partialTick = graphics.partialTicks();

    // ...
}
```

GUI elements may also implement `Updatable` to handle any logic that should occur immediately before extraction, as ideally, `extractRenderState` should be purely a getter to construct the state. These 'updates' are handled within the `update` method, only taking in the delta tracker. Vanilla uses this to handle any time specific variables and the mouse hover state in `AbstractSelectionList`s:

```java
// In some `Updatable` subtype
// Usually on some `Renderable` subtype
private int size;

@Override
public void update(DeltaTracker deltaTracker) {
    // Perform any logic required for extraction.
    this.size = Mth.lerp(deltaTracker.getGameTimeDeltaTicks(), 0, 100);
}

@Override
public void extractRenderState(GuiGraphicsExtractor graphics) {
    // Only use the values instead of updating them.
    graphics.horizontalLine(0, this.size, 0, 0xFFFFFFFF);
}
```

Additionally, all `GuiGraphicsExtractor` methods that take in a `RenderPipeline` now take in a `GuiPipeline`. `GuiPipeline`s are wrappers around the `RenderPipeline`, either constructed from its `GuiRenderPipelineVariant` or supplied directly. Each pipeline is given a key that increments with each construction to use when sorting the extracting elements for rendering to the screen. Like the dynamic pipelines above, how each pipeline variant maps to its previous render pipeline can be found in the changelog, or directly inferred through its field name.

```java
// Creating your own pipeline can be down by providing a variant or
// supplying your own pipeline.
public static final GuiPipeline EXAMPLE_GUI_PIPELINE = GuiPipeline.of(
    // From dynamic pipeline construction example.
    () -> example(new ExampleParameters(false))
);

// In some `Renderable` subtype
@Override
public void extractRenderState(GuiGraphicsExtractor graphics) {
    // Pass the created gui pipeline.
    graphics.blit(EXAMPLE_GUI_PIPELINE, /* ... */);
}
```

## Object Groups

Object collections (i.e., `WeatheringCopperCollection`, `ColorCollection`) have been further abstracted into a common interface known as a `Group`. A `Group` defines three methods: `asList` to return all stored objects as a list, `forEach` to loop through every object, and `map` to transform the objects into another type.

This addition replaces direct usage of collections inside of `BlockItemTagAppend#addAll`, allowing for any `Group` to be added, provided it is a group of `ResourceKey`s or `BlockItemId`s.

```java
// An example group.
public record ExampleCollection<T>(
    T value1, T value2, T value3, T value4
) implements Group<T> {

    @Override
    public List<T> asList() {
        Builder<T> builder = ImmutableList.builderWithExpectedSize(4);
        this.forEach(builder::add);
        return builder.build();
    }

    @Override
    public void forEach(final Consumer<T> consumer) {
        consumer.accept(this.value1);
        consumer.accept(this.value2);
        consumer.accept(this.value3);
        consumer.accept(this.value4);
    }

    @Override
    public <U> Group<U> map(final Function<T, U> mapper) {
        return new ExampleCollection<>(
            mapper.apply(this.value1),
            mapper.apply(this.value2),
            mapper.apply(this.value3),
            mapper.apply(this.value4)
        );
    }
}

// An example use for the group.
public static final ExampleCollection<Block> RAILS = new ExampleCollection<>(
    Blocks.RAIL,
    Blocks.POWERED_RAIL,
    Blocks.ACTIVATOR_RAIL,
    Blocks.DETECTOR_RAIL
);

// For some `BlockItemTagAppender<Block>` appender
// Adds all elements in the collection to the associated tag.
appender.addAll(RAILS.map(rail -> rail.builtInRegistryHolder().key()));
```

## Slot Widgets

Every slot on the screen now has its own `SlotWidget`, allowing it all the features a normal `Renderable` and `NarratableEntry` element has. As such, all `Slot` references in the client UI methods have been replaced with `SlotWidget`.

`SlotWidget`s are populated through `updateSlotWidgets`, which is called on `init` or whenever the widget elements change (i.e., moving between tabs, revealing new items in the menu). This method calls `setSlotWidgets`, which actually updates the elements within the screen. These widgets are then handled the same way slots were, just using the rendering element alternative.

To better support the widget style, `Slot`s now must specify a `Slot$Section` in the constructor, which just represents the 'group' a slot belongs to (e.g., `EQUIPMENT`, `CONTAINER`, `INPUT`). These sections are used to group the widgets into `SlotGroup`s, which determine a general interaction and narration order. Elements within the same 'group' are ordered by whichever was added first.

```java
public class ExampleMenu extends AbstractContainerMenu {

    public ExampleMenu(int containerId, Inventory inventory, Container container) {
        super(...);
        // ...

        // Add the slots
        for (int x = 0; x < 5; x++) {
            // The section is added at the end.
            // Since it represents the container passed into the menu, we use `CONTAINER`.
            this.addSlot(new Slot(container, x, x * 18, 0, Slot.Section.CONTAINER));
        }

        for (int y = 0; y < 3; y++) {
            for (int x = 0; x < 9; x++) {
                // Inventory slots are added to the `INVENTORY` section, and so on.
                this.addSlot(new Slot(inventory, x + (y + 1) * 9, 8 + x * 18, 51 + y * 18, Slot.Section.INVENTORY));
            }
        }

        // ...
    }
}
```

Additionally, a slot can specify a unique `Component` via `getNarrationName` to use during narration. If `null`, it then uses the `SlotGroup#getMessage`, or if none is found, just the slot contents.

```java
public class ExampleSlot extends Slot {

    public Slot(Container container, int slot, int x, int y, Slot.Section section) {
        super(container, slot, x, y, section);
    }

    @Override
    public Component getNarrationName() {
        // Set the name of the slot to say during narration.
        return Component.literal("This is an example! You should be using `Component#translatable`.");
    }
}
```

On the `AbstractContainerScreen` side, unless you are updating how slots display on the screen (e.g. with a recipe book or just switching items), then there is no change to the base implementation. Otherwise, `updateSlotWidgets` should either be overridden, or called whenever the screen's slots should be updated.

## Block Sound Sets

`SoundType` has been replaced with `BlockSoundSet`, a world datapack registry, that provides the common interaction sounds for blocks.

```json5
// A file located at:
// - `data/examplemod/block_sound_set/example_sound.json
{
    // When present, the sound to play when the block is broken.
    // Must be a registered `SoundEvent`.
    "break_sound": "minecraft:block.stone.break",
    // When present, the sound to play when the block landed on
    // after taking damage from falling.
    // Must be a registered `SoundEvent`.
    "fall_sound": "minecraft:block.stone.fall",
    // When present, the sound to play when the block is being hit
    // (e.g., player breaking).
    // Must be a registered `SoundEvent`.
    "hit_sound": "minecraft:block.stone.hit",
    // When present, the sound to play when the block is placed
    // into the world.
    // Must be a registered `SoundEvent`.
    "place_sound": "minecraft:block.stone.place",
    // When present, the sound to play when the block is stepped
    // on by an entity.
    // Must be a registered `SoundEvent`.
    "step_sound": "minecraft:block.stone.step",
    // The pitch to play the block sounds at.
    // Must be a value between [0.00001, 2].
    // Defaults to 1.
    "pitch": 0.5,
    // The volume to play the block sounds.
    // Must be a value between [0.00001, 10].
    // Defaults to 1.
    "volume": 0.5
}
```

The sound set a block uses can be set through `Block$Properties#sound`. If no sound should be played, use `noSound` instead. All blocks default to using `BlockSoundSets#STONE`.

```java
// For some block.
new Block(
    Block.Properties.of()
        // Takes in the `ResourceKey` of the sound set.
        .sound(ResourceKey.create(Registries.BLOCK_SOUND_SET, Identifier.fromNamespaceAndPath("examplemod", "example_sound")))
);
```

## Optional Sounds

Most sound fields across the various datapack registry objects have been marked as `Optional`, meaning that if a sound is not specified, none will play.

## A Singular Fluid

Flowing and source fluids have been combined into a single `Fluid` instance. The source and flowing state are checked via `isSource`. `FlowingFluid` differentiates source and flowing through the `BlockStateProperties#SOURCE` boolean property. `isFalling` is also added for fluids flowing downwards due to gravity, which is handled by `BlockStateProperties#LEVEL_FLOWING` if the value is 8 and the fluid is not a source.

Implementation-wise, this means that the `$Flowing` and `$Source` subclasses are no longer needed, along with `FlowingFluid#getFlowing()` and `getSource()`. As each fluid now represents all possible states, tag comparison is no longer necessary and can be done directly by comparing the `Fluid`s via the `FluidState` passed around. Additionally, `Fluid`s now take in a `Fluid$Properties`, which is responsible for setting the associated bucket item, sound event on bucket pickup, the drip particle, its explosion resistance, whether the fluid randomly ticks, the amount of drag it puts on entities moving through, the type of fog to display when the camera is within the fluid, and the scalar to apply to the entity's fall distance when falling through the fluid.

```java
// Assume we have some `ExampleFluid` extends `FlowingFluid` with the
// same constructor arguments.
public static final ExampleFluid EXAMPLE_FLUID = new ExampleFluid(
    // Construct the fluid properties
    Fluid.Properties.of()
        // The `ResourceKey` of the item representing the fluid in a bucket.
        .bucketItem(ItemIds.APPLE)
        // The `SoundEvent` to play when picked up by a bucket.
        // If not set, no sound is played.
        .soundEvent(SoundEvents.BUCKET_FILL)
        // The particle that drips through other blocks when this fluid is above.
        // If not set, there is no drip particle.
        .dripParticle(ParticleTypes.DRIPPING_WATER)
        // The explosion resistance of the fluid. When calculating whether the
        // associated block breaks, it will choose the maximum resistance between
        // the fluid and the block.
        // Defaults to 0f.
        .explosionResistance(100f)
        // When set, `Fluid#randomTick` is called based on the random tick speed
        // game rule.
        .randomTicking()
        // The amount of drag an entity feels when moving through the fluid. What
        // direction that drag is felt in depends on the movement implementation.
        // Defaults to 1f.
        .drag(0.8f)
        // The type of fog to display when the camera is within the fluid. As an
        // enum, only the vanilla fog types are available (e.g., WATER, LAVA).
        // Defaults to NONE.
        .fogType(FogType.LAVA)
        // The scalar applied to the fall distance of the entity when falling
        // through the fluid. Usually a value between 0-1 to reduce damage.
        // Defaults to 0f.
        .fallDistanceMultiplier(0.5f)
);
```

Additionally, the `minecraft:swimmable` fluid tag was added to determine whether an entity can swim in the fluid.

## Debug Facts

The debug screen has been rewritten to better organize information into 'groups' with understandable contents, or 'facts'.

On its most basic level, `DebugScreenEntry`s add their elements to the `DebugScreenDisplayer` via `addToGroup` (replaces `addLine`) or `addFactToGroup`, which takes in a `DebugGroup` to display under, along with the information to display. For a given group, debug elements are displayed in the following order: any `DebugFact`s added via `addFactToGroup`, then lines added through `addToGroup`, and then finally the `DebugCustomRenderer` for non-text elements. As lines remain the same from previous versions, this will focus on `DebugFact`s and `DebugCustomRenderer`s.

`DebugFact` is essentially a `Component` wrapper, where a call to any of its methods to add data appends a sibling `Component`. There are many methods of doing so (e.g., `DebugFact#text`, `value`) which all delegate to `MutableComponent#append`. `DebugScreenDisplayer#addFactToGroup` constructs a fact by taking the `String` name of the fact, followed by a consumer to build the backing `Component`:

```java
// A debug entry example.
public class DebugExample implements DebugScreenEntry {

    @Override
    public void display(DebugScreenDisplayer displayer, @Nullable Level serverOrClientLevel, @Nullable LevelChunk clientChunk, @Nullable LevelChunk serverChunk) {
        // Adds a fact to display.
        // Will show up as 'Example Fact: Hello world!'.
        displayer.addFactToGroup(
            // The group to display the fact under in the debug menu.
            DebugGroups.MISC,
            // The name of the fact being displayed.
            // Will show up before the fact followed by a ':'.
            "Example Fact",
            // A builder to construct the debug fact component.
            fact -> fact.value("Hello world!")
        );
    }
}
```

`DebugCustomRenderer` displays last, used adding debug elements that cannot be represented as text. `extract` submits the elements to render to the screen. `height` and `width` meanwhile are used to properly align the element on screen (especially on the right side) such that no other debug information is drawn underneath, along with draw the background box for the group:


```java
// A debug entry example.
public class DebugExample implements DebugScreenEntry {

    @Override
    public void display(DebugScreenDisplayer displayer, @Nullable Level serverOrClientLevel, @Nullable LevelChunk clientChunk, @Nullable LevelChunk serverChunk) {
        // Adds a custom renderer to display items.
        displayer.addFactToGroup(
            // The group to display the fact under in the debug menu.
            DebugGroups.MISC,
            // The debug renderer to display in the group.
            new DebugCustomRenderer() {

                @Override
                public void extract(GuiGraphicsExtractor graphics, int left, int top, DebugColumn.Side side) {
                    // Submit the items to display.
                    // 'left' represents the starting X of the group.
                    // 'top' represents the starting Y of the element in the group.
                    graphics.item(new ItemStack(Items.DIRT), left, top);
                }

                @Override
                public int height() {
                    // The height of the element to render.
                    // This is technically oversimplified as it should be using the bounds
                    // initialized in `GuiItemRenderState`, which is not easily accessible.
                    return 16;
                }

                @Override
                public int width(int groupWidth) {
                    // The width of the element to render.
                    // This is technically oversimplified as it should be using the bounds
                    // initialized in `GuiItemRenderState`, which is not easily accessible.
                    return 16;
                }
            }
        );
    }
}
```

Custom `DebugGroup`s can be created quite easily via `DebugGroup$Builder`, calling either `titled` if the group should have a title header, or `titleless` if no header is given. Then, along with any configurations, the group is built by `build`, which can then be added to the `DebugScreenDisplayer`:


```java
// A debug group example.
// Note that the display order of debug groups is just whichever is encountered
// first in the debug entries.
public static final DebugGroup EXAMPLE_GROUP = DebugGroup.Builder.titled(
    // The name of the group.
    // Will be displayed left-aligned before any lines, facts, or renderers.
    "Example Group"
).withAccentColor(
    // The RGB color to act as a window sidebar spanning the group height.
    // Will be displayed on the left or right depending on which side its on.
    0xFF00FF
).withPreferredColumn(
    // The side the group will be displayed on, as long as the column is not full.
    // If the column is full, then the opposite column will be used first, then alternating
    // depending on fullness.
    DebugColumn.Side.RIGHT
).build();

// A debug entry example.
public class DebugExample implements DebugScreenEntry {

    @Override
    public void display(DebugScreenDisplayer displayer, @Nullable Level serverOrClientLevel, @Nullable LevelChunk clientChunk, @Nullable LevelChunk serverChunk) {
        displayer.addToGroup(
            // The group to display the fact under in the debug menu.
            DebugGroups.EXAMPLE_GROUP,
            "Example text"
        );
    }
}
```

## Debug Environment Attributes

A new debugger has been added for debugging the values of environment attributes. Only the `-DMC_DEBUG_ENABLED` JVM argument must be added (or if you are running in an IDE) to enable this feature.

The debugger is made up of two parts: the debug screen text `environment_attribute` and the heatmap renderer `visual_environment_attribute`. Both of these are influenced from the `DebugEnvironmentAttributeOptionsScreen`, opened by pressing 'F3 + 5' by default.

Inside the screen are two tabs: 'Attributes' and 'Layers'. The 'Attributes' tab list all environment attributes registered to `BuiltInRegistries#ENVIRONMENT_ATTRIBUTE`. By default, '(none)' is selected, meaning no attribute data will be displayed.

Clicking on any of the environment attributes in this tab will have its information relayed to the debugger. The debug screen text will display the name of the attribute followed by its attribute type and whether it is positional (can be set in other than the dimension context). Underneath that, it will display the default value followed by each layer that modifies that value, along with the result each layer provides. At the very bottom is the final result computed after all modifiers. If the attribute type is a `Vector3fc` or `Vector4fc`, it will display the associated color next to the value.

Each layer can that modifies the value be found within the 'Layers' tab. The layers are as follows (extracted from `EnvironmentAttributeSystem#kindName`): 'Constant', 'Biome', 'Timeline', 'Time-based', and 'Positional'. Dimensions are bundled into 'Constant' while weather and sky light have multiple 'Time-based' layers. The layers can be disabled within the 'Layers' tab by turning the layer to 'OFF', which will affect the result used in-game.

The heatmap renderer is another method of display values for attributes that may not have such an obvious effect. The heatmap is a 32x32 grid centered at the player's position. Each position will display a cuboid representing the value as a color. In multiplayer worlds, if the attribute is not syncable, then this will be replaced with an `!`.

What color the heatmap displays depends on the value type of the attribute. If the attribute type is a `Vector3fc` or `Vector4fc`, the value is treated as a RGB or ARGB color. If a `Boolean`, then it will display red for false and green for true. If a `Number` or `List`, then the heatmap will be completely gray, not providing any useful information. Any other object will be converted to a string and hashed, turning that value into a color.

## Command Shift

Command arguments have been rewritten, replacing direct `ArgumentType` implementations and `ArgumentTypeInfo`s with their legacy method of serialization with `SerializableArgument`s: handling the parsing of a command with their `$Type` managing serialization through codecs. This implementation also changes how registries and feature flags are obtained within commands, having the arguments passed the info within a `ParseContext` rather than through the `CommandBuildContext`, which is now removed.

`SerializableArgument` provides five methods: two which must be implemented, and three which are defaulted. The two required are `parse`, which parses the command from a reader given the provided `ParseContext`, analogous to `ArgumentType#parse`; and `type`, which handles serialization, replacing `ArgumentTypeInfo`. The three defaulted methods are `listSuggestions`, which is the same as `ArgumentType#listSuggestions`; `getExamples`, the same as `ArgumentType#getExamples`; and `toBrigadier`, which converts this argument into the `ArgumentType` that Brigadier understands. Under normal circumstances, the only method you should never need to touch is `toBrigadier`.

`SerializableArgument` also has a number of subtypes providing basic abstractions for common use cases:

- `SerializableArgument$ContextFree` if you do not require access to the `ParseContext` (registries, feature sets, permissions)
    - `StringRepresentableArgument` for enums that implement `StringRepresentable`
- `ResourceOrIdArgument` for obtaining a basic registry entry representation (i.e., the object itself without any stateful information)
    - `ResourceOrIdArgument$Simple` for obtaining a `Holder`-wrapped registry entry
    - `ValidatableResourceOrIdArgument` for obtaining a reloadable registry entry that implements `Validatable`
- `ParserBasedArgument` which uses a `CommandArgumentParser` to parse the command, typically through a `Grammar` (e.g., encoded JSONs or NBTs)

As for the `SerializableArgument$Type`, this is just a record containing the `MapCodec` and `StreamCodec` used to construct the `SerializableArgument`. The type must be registered to `BuiltInRegistries#COMMAND_ARGUMENT_TYPE` for the command information to be properly synced.

```java
// A basic command argument example.
// Since we are using a string representable enum (Rarity), it makes sense
// to subclass `StringRepresentableArgument`.
public class RarityArgument extends StringRepresentableArgument<Rarity> {

    // As the constructor takes in no arguments, we can make use of
    // `SerializableArgument#singletonType` to construct the type for
    // the argument. This is simply a wrapper around the unit codec calls.
    private static final RarityArgument INSTANCE = new RarityArgument();
    public static final SerializableArgument.Type<RarityArgument> TYPE =
        SerializableArgument.singletonType(INSTANCE);
    
    // The constructor can be private as the argument is always created
    // through its type.
    private RarityArgument() {
        super(
            // The codec used for the argument.
            Rarity.CODEC,
            // The supplier for the array of values that can be used by this argument.
            Rarity::values
        );
    }

    // `#parse`, `#listSuggestions`, `#getExamples` are already implemented for us on the superclass.

    @Override
    public SerializableArgument.Type<RarityArgument> type() {
        // Return the argument type.
        return TYPE;
    }

    // The methods used to create the `ArgumentType` and get the value within the command
    // remain almost the same.

    // The argument type should match the generic passed to `SerializableArgument`.
    public static ArgumentType<Rarity> rarity() {
        // Getting the argument type is done by calling `SerializableArgument#toBrigadier`.
        // If your argument has parameters in its constructor, you would add them to this
        // method and then call `toBrigadier` on the constructed argument.
        return INSTANCE.toBrigadier();
    }

    public static Rarity getRarity(CommandContext<?> context, String name) {
        // This method remains exactly the same for basic uses cases. More
        // complex ones may read the information from the `CommandContext`.
        return context.getArgument(name, Rarity.class);
    }
}

// In some registration method.
Registry.register(
    // The registry to register to.
    BuiltInRegistries.COMMAND_ARGUMENT_TYPE,
    // The identifier of the argument type.
    Identifier.fromNamespaceAndPath("examplemod", "rarity"),
    // The argument type to register.
    RarityArgument.TYPE
);
```

Using the `ArgumentType` within a command remains the same. Just remove any `CommandBuildContext` arguments.

There are also some changes to how custom suggestion providers are constructed. Instead of being done directly through a `SuggestionProvider`, they are now handled via `CustomSuggestion`s. `CustomSuggestion`s are similarly separated into two implementations: `SerializableCustomSuggestion` for registered suggestion providers (i.e., suggestions previously registered in `SuggestionProviders`), and `ServerOnlyCustomSuggestion` for suggestions that ask the server via `ServerboundCommandSuggestionPacket` (previously `SharedSuggestionProvider`).

Creating a suggestion that queries data from the server can be done via `SuggestionProviders#serverOnly`. This takes in a `ServerOnlyCustomSuggestion`, which constructs the `Suggestions` future using the `MinecraftServer`, `CommandContext`, and `SuggestionsBuilder`. The helpers that existed previously in `SharedSuggestionProvider` were moved to `SuggestionContext`, which are called within the method:

```java
// The generic is the `CommandSourceStack` as that matches the generic
// of the `CommandDispatcher` used to register commands.
public static final SuggestionProvider<CommandSourceStack> SUGGEST_SERVER_LINKS = SuggestionProviders.serverOnly(
    // Takes in the `MinecraftServer`, `CommandContext`, and `SuggestionsBuilder`,
    // returning the `CompletableFuture<Suggestions>`.
    // `SuggestionContext` provides the helpful resources for creating the suggestions.
    // If you need the values on the `SuggestionContext` itself, it can be obtained via
    // `CommandContext#getSource`.
    (server, ctx, builder) -> SuggestionContext.suggest(
        server.serverLinks().entries().stream().map(e -> e.link().toString()), builder
    )
);
```

`SerializableCustomSuggestion` handles getting suggestions on either side. Each implementation must implement two methods: `type`, which handles the serialization of the custom suggestion; and `generate`, which creates the `Suggestions` future. The `SerializableCustomSuggestion$Type` must be registered to `BuiltInRegistries#COMMAND_SUGGESTION_TYPE`:

```java
// A custom suggestion example.
public class SuggestItemModels implements SerializableCustomSuggestion {

    // As the constructor takes in no arguments, we can make use of
    // `SerializableCustomSuggestion#singletonType` to construct the type for
    // the suggestion. This is simply a wrapper around the unit codec calls.
    private static final SuggestItemModels INSTANCE = new SuggestItemModels();
    public static final SerializableCustomSuggestion.Type<SuggestItemModels> TYPE =
        SerializableCustomSuggestion.singletonType(INSTANCE);
    
    // The constructor can be private as the suggestion is always created
    // through its type.
    private SuggestItemModels() {}

    @Override
    public SerializableCustomSuggestion.Type<SuggestItemModels> type() {
        // Return the suggestion type.
        return TYPE;
    }

    @Override
    public CompletableFuture<Suggestions> generate(CommandContext<? extends SuggestionContext> context, SuggestionsBuilder builder) throws CommandSyntaxException {
        // Create the future containing the suggestions.

        // To handle client / server separation, vanilla makes use of methods on
        // the `SuggestionContext` which it then implements on the server and
        // client.
        // There is no easy way to make use of custom suggestions with this,
        // so this example will rely on checking for the `ClientSuggestionContext`.
        // However, this is not a full-proof solution, so consult your mod loaders
        // on how to achieve server / client safety.
        if (context.getSource() instanceof ClientSuggestionContext) {
            return SuggestionContext.suggestResource(
                // This assumes that `ModelManager#bakedItemStackModels` was made public
                // somehow.
                Minecraft.getInstance().getModelManager().bakedItemStackModels.keySet(),
                builder
            );
        }
        return SuggestionContext.suggestResource(Stream.empty(), builder);
    }

    // Get the suggestion provider to pass in during command creation.
    public static SuggestionProvider<CommandSourceStack> suggestItemModels() {
        // Getting the argument type is done by calling `SerializableCustomSuggestion#toBrigadier`.
        // If your argument has parameters in its constructor, you would add them to this
        // method and then call `toBrigadier` on the constructed argument.
        return INSTANCE.toBrigadier();
    }
}

// In some registration method.
Registry.register(
    // The registry to register to.
    BuiltInRegistries.COMMAND_SUGGESTION_TYPE,
    // The identifier of the suggestion type.
    Identifier.fromNamespaceAndPath("examplemod", "item_models"),
    // The suggestion type to register.
    SuggestItemModels.TYPE
);
```

## Entity-Spawning Items

`DataComponents#ENTITY_DATA` now represents any item that holds entity data that can be summoned. As such, items like `BoatItem` and `MinecartItem` no longer take in an `EntityType`, instead setting the entity to spawn on the data component. Likewise, `Item$Properties#spawnEgg` has been renamed to `spawns`. Note that a subclass is still required to spawn the entity into the world.

```java
// Assume we have a class called `SpawningItem` extends `Item`
public static final SpawningItem PIG_SPAWNING_ITEM = new SpawningItem(
    // Denotes that this item can spawn a pig.
    new Item.Properties().spawns(EntityTypes.PIG)
);
```

## Datapack Dispension

The behaviors when specific items are in a dispenser have been rewritten into a datapack registry format. The actual association of `Item` to its behavior is now a `DataComponents#DISPENSE_BEHAVIOR` component, holding the referenced (or inlined) datapack entry. The datapack system functions similarly to features and placements, where a `MapCodec` is used as the behavior type registered to the static registry `BuiltInRegistries#DISPENSE_BEHAVIOR_TYPE`, followed by the `List<DispenseBehavior>`s (replacing `DispenseItemBehavior`) registered to the world datapack registry `Registries#DISPENSE_BEHAVIOR`.

`DispenseBehavior` only has one method to implement: `execute`. This is exactly the same as the previous `DispenseItemBehavior#dispense`, except that the method now returns a `$DispenseResult`. `$DispenseResult` can be one of three possible results: `$DispenseResult$Success` for a successful dispense of the item; `$Failure` when the dispense failed and should try the next dispense method in the list, and `$StoppingFailure` for when the dispense failed and should not try the remaining dispense methods. These are created through `$DispenseResult#success`, `failure`, and `stoppingFailure`; repsectively. Only `success` has an argument, taking in the remaining `ItemStack` to dispense.

`DispenseBehavior` also have three defaulted methods: `playSuccessSound`, `playFailureSound`, and `playAnimation`. `playSuccessSound` and `playFailureSound` are the sounds that play when the dispenser has successfully dispensed or failed to dispense the item. Note that `playFailureSound` will only execute for a `$StoppingFailure` result; otherwise, the default failure sound will play. `playAnimation` is responsible for displaying the particles coming out of the dispenser. However, `playAnimation` will only execute for a `$Success` or `$StoppingFailure` result; otherwise playing the default animation.

```java
// A `DispenseBehavior` example.
public class DropAllDispenseBehavior implements DispenseBehavior {

    // As the constructor takes in no arguments, we can make use of
    // `MapCodec#unit` to construct the type for the behavior.
    public static final DropAllDispenseBehavior INSTANCE = new DropAllDispenseBehavior();
    public static final MapCodec<DropAllDispenseBehavior> MAP_CODEC = MapCodec.unit(INSTANCE);
    
    // The constructor can be private as it contains no arguments
    // and we construct a static instance to use.
    private DropAllDispenseBehavior() {}

    @Override
    public DispenseBehavior.DispenseResult execute(BlockSource source, ItemStack dispensed) {
        // Executes the dispenser behavior.
        // There is no limit to how many items can be dispensed at once.
        DropItemDispenseBehavior.spawnItem(source, dispensed.copy());

        // On success, return what is left in the dispenser.
        return DispenseBehavior.DispenseResult.success(ItemStack.EMPTY);
    }
}

// In some registration method.
Registry.register(
    // The registry to register to.
    BuiltInRegistries.DISPENSE_BEHAVIOR_TYPE,
    // The identifier of the dispense behavior.
    Identifier.fromNamespaceAndPath("examplemod", "drop_all"),
    // The dispense behavior type to register.
    DropAllDispenseBehavior.MAP_CODEC
);
```

The dispense behavior can then be datagenned to `Registries#DISPENSE_BEHAVIOR` as a `List<DispenseBehavior>`:

```java
// For some world `RegistrySetBuilder` builder

// Create the resource key to register to.
public static final ResourceKey<List<DispenseBehavior>> EXAMPLE_BEHAVIOR
    = ResourceKey.create(
        Registries.DISPENSE_BEHAVIOR,
        Identifier.fromNamespaceAndPath("examplemod", "example_behavior")
    );

// Add the entry to the registry builder.
builder.add(Registries.DISPENSE_BEHAVIOR, bootstrap -> {
    bootstrap.register(
        EXAMPLE_BEHAVIOR
        // A list of behaviors is provided to emulate different
        // behaviors in different scenarios. If a behavior always
        // succeeds or stop fails, it should be the last
        // behavior in the list.
        List.of(
            EquipSulfurCubeDispenseBehavior.INSTANCE,
            DropAllDispenseBehavior.INSTANCE
        )
    );
});
```

And the JSON:

```json5
// For `data/examplemod/dispense_behavior/example_behavior.json`
[
    {
        "type": "minecraft:equip_sulfur_cube"
    },
    {
        "type": "examplemod:drop_all"
    }
]
```

An `Item` can then use this behavior by providing `$Properties#dispensed` with the `ResourceKey`:

```java
public static final Item PIG_SPAWNING_ITEM = new Item(
    // Sets the behavior of the item when dispensed.
    new Item.Properties().dispensed(EXAMPLE_BEHAVIOR)
);
```

## Placement Domains

`PlacementModifier`s must now specify the horizontal domain where a feature can be placed. This is done through `modifyXzDomain`, which takes in the previous domain (either modified by a different `PlacementModifier` or `0` for the original domain) and returns the new domain. Vanilla uses the domains as a validity check to make sure features can only start with `[-16, 31]` of the origin for each chunk.

```java
// An example `PlacementModifier`.
public record CenteredOffsetPlacement(IntProvider xzSize, int center) implements PlacementModifier {
    // The type used to register the placement.
    public static final MapCodec<CenteredOffsetPlacement> CODEC = RecordCodecBuilder.mapCodec(
        instance -> instance.group(
            IntProviders.codec(1, 16).fieldOf("xz_size").forGetter(CenteredOffsetPlacement::xzSize),
            ExtraCodecs.intRange(0, 15).fieldOf("center").forGetter(CenteredOffsetPlacement::center)
        ).apply(instance, CenteredOffsetPlacement::new)
    );

    @Override
    public MapCodec<CenteredOffsetPlacement> codec() {
        return CODEC;
    }

    @Override
    public void modify(PlacementContext context, RandomSource random, BlockPos origin, Consumer<BlockPos> output) {
        // The modifier offsets the placement by the provided XZ size, subtracting the center value.
        int x = this.xzSize.sample(random);
        int z = this.xzSize.sample(random);
        output.accept(origin.offset(x - this.center, 0, z - this.center));
    }

    @Override
    public InclusiveRange<Integer> modifyXzDomain(InclusiveRange<Integer> inputDomain) {
        // Must match the horizontal domain.
        return new InclusiveRange<>(
            // The minimum possible value that can be outputted relative to the origin.
            inputDomain.minInclusive() + this.xzSize.minInclusive() - this.center,
            // The maximum possible value that can be outputted relative to the origin.
            inputDomain.maxInclusive() + this.xzSize.maxInclusive() - this.center
        );
    }
}
```

## Not a `RuleTestType`, but a `MapCodec`

Rule test types have joined the unrolling club, as `RuleTestType` is removed and replaced with a `MapCodec<RuleTest>`. As such, `RuleTest#getType` is now `codec` to return the registered `MapCodec`. Additionally, `RuleTest` is now an interface from an abstract class, meaning that the `codec` method is now `public`. All other signatures remain the same.

```java
// A Rule test example.
public record RandomTest(float probability) implements RuleTest {
    // The map codec used as the registry object.
    public static final MapCodec<RandomTest> CODEC = Codec.FLOAT.fieldOf("probability")
        .xmap(RandomTest::new, RandomTest::probability);

    @Override
    public boolean test(BlockState state, BlockPos pos, RandomSource random) {
        return random.nextFloat() < this.probability;
    }

    // Replaces `getType`.
    @Override
    public MapCodec<RandomTest> codec() {
        // Return the registry object.
        return CODEC;
    }
}

// Register the map codec to the appropriate registry.
Registry.register(
    BuiltInRegistries.RULE_TEST_TYPE,
    Identifier.fromNamespaceAndPath("examplemod", "random"),
    RandomTest.CODEC
);
```

## When Something is a Context User

`LootContextUser` is an interface that defines some object requires a parameter from the `ContextKeySet` in a `LootContext`. Previously, almost all objects involved in constructing a `LootTable` were considered `LootContextUser`s. However, not every one of these implementations actually directly require a parameter value to function.

As such, `LootItemConditionalFunction`, `SlotSource`, `LootItemCondition`, `NbtProvider`, and `ScoreboardNameProvider` no longer implement `LootContextUser` directly. Instead, subtypes either directly implement `LootContextUser` (e.g., `ContextNbtProvider`, `RangeSlotSource`) or have a base subtype (e.g., `LootItemConditionalFunction$ContextUser`). `LootItemCondition` is the odd one out as it does have its own `LootItemCondition$ContextUser`, but it does not extend `LootContextUser`.

As such, any one of these subtypes should be updated based on whether the implementation themselves require the loot parameters directly (i.e., `LootContextUser#getRequiredParams` or `LootItemCondition$ContextUser#requiredContextParams` are not empty). For example, `EnchantmentActiveCheck` requires the `LootContextParams#ENCHANTMENT_ACTIVE` parameter, so it implements the context user. On the other hand `CompositeLootItemCondition` does not directly use or require a loot parameter, so it does not implement the context user.

## Pathfinding Tags

Some `PathType`s now have an associated block tag `minecraft:pathfinding/*`, allowing entity navigation to treat the block as belonging to a specific group it can pathfind through or around. Most `PathType`s still remain explicitly checked for or computed.

## Biomes are Noise Biomes, but also Biomes

A large portion of the codebase around chunk generators resolving biomes has been further specified. Most of the 'biome resolver' classes and methods were renamed to 'noise biome resolvers' (e.g., `BiomeResolver` -> `NoiseBiomeResolver`). However, the original biome resolver methods and classes still remain, just under the connotation that the backing data used to resolve the biome may not specifically be directly from the generated noise.
