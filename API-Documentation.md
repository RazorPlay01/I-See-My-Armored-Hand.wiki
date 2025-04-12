# API Documentation

The ISMAH API allows mod developers to register custom armor renderers for first-person view. This guide explains how to use the API to make your armor compatible with ISMAH.

## Overview
ISMAH provides a simple registry system through the `ArmorRendererRegistry` class. Mod developers implement the `CustomArmorRenderer` interface to define how their armor should render on the player's arm in first-person perspective.

## Key Classes and Interfaces
- **ArmorRendererRegistry**: Manages the registration of custom renderers.
  - `register(CustomArmorRenderer renderer)`: Adds a renderer to the registry.
  - `getRenderer(ItemStack stack)`: Retrieves the appropriate renderer for an `ItemStack`.
- **CustomArmorRenderer**: Interface for defining custom rendering logic.
  - `canRender(ItemStack stack)`: Checks if the renderer handles the given `ItemStack`.
  - `render(...)`: Renders the armor on the player's arm.
  - `renderArmor(...)`: Default method for rendering armor with a model and texture.

## How to Use the API
1. **Implement CustomArmorRenderer**:
   - Create a class that implements `CustomArmorRenderer`.
   - Define `canRender` to check for your mod's armor items.
   - Implement `render` to specify how the armor should be drawn.

2. **Register Your Renderer**:
   - During mod initialization, call `ArmorRendererRegistry.register(new YourRenderer())`.

3. **Test Your Implementation**:
   - Ensure your armor renders correctly in first-person view.
   - Verify compatibility with other mods using ISMAH.

## Example Implementation
Below is an example of how to implement a renderer for a custom armor item:


    package com.example.mod;

    import com.github.razorplay01.ismah.api.CustomArmorRenderer;
    import com.mojang.blaze3d.vertex.PoseStack;
    import net.minecraft.client.Minecraft;
    import net.minecraft.client.model.HumanoidModel;
    import net.minecraft.client.renderer.MultiBufferSource;
    import net.minecraft.resources.ResourceLocation;
    import net.minecraft.world.entity.HumanoidArm;
    import net.minecraft.world.entity.LivingEntity;
    import net.minecraft.world.item.ItemStack;

    public class MyCustomArmorRenderer implements CustomArmorRenderer {
        @Override
        public boolean canRender(ItemStack stack) {
            return stack.getItem() instanceof MyCustomArmorItem;
        }
    
        @Override
        public void render(PoseStack poseStack, MultiBufferSource vertexConsumers, int light, ItemStack stack, HumanoidArm arm,     HumanoidModel<LivingEntity> playerModel) {
            renderArmor(
                poseStack, vertexConsumers, light, stack, arm, playerModel,
                new MyCustomArmorModel(Minecraft.getInstance().getEntityModels().bakeLayer(MyModelLayers.CUSTOM_ARMOR)),
                ResourceLocation.fromNamespaceAndPath("examplemod", "textures/armor/custom_armor.png")
            );
        }
    }

## Example Fabric Implementation
***

    public class ExampleMod implements ClientModInitializer {
        @Override
        public void onInitializeClient() {
            ArmorRendererRegistry.register(new MyCustomArmorRenderer());
        }
    }

## Example NeoForge Implementation
***
    @Mod(ExampleMod.MOD_ID)
    public class ExampleMod {
        public void ExampleMod(IEventBus eventBus) {
            ArmorRendererRegistry.register(new MyCustomArmorRenderer());
        }
    }

## Notes
***

- Renderers are checked in the order they are registered. The first renderer that returns true for canRender is used.
- Use renderArmor for standard humanoid armor rendering, or implement custom logic in render for unique effects.
- Ensure your model and texture paths are correct to avoid rendering issues.

---
[Back to Home](https://github.com/RazorPlay01/I-See-My-Armored-Hand/wiki) | [Next: FAQ](https://github.com/RazorPlay01/I-See-My-Armored-Hand/wiki/FAQ)