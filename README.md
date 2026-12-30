# DoshirakVisuals
Custom visual resource pack for Minecraft Bedrock Edition

## v1.0.9 — Sky styles
Choose the pack's gear/settings in Minecraft and select a subpack (default sky, Purple Nebula, Aurora, or Pink Sunset). Reopen the world if necessary. The in-world DV gallery previews the three custom skies; it does not switch subpacks live. Custom cubemaps target the Overworld; renderer and game version may affect appearance. If the sky is obscured, try disabling clouds. Inventory and crafting backgrounds now use 20% opacity in classic and pocket UI.

## v1.0.10 — Complete sky gallery
All six custom sky presets from the original design: Sunset, Galaxy, Aurora, Blood Moon, Realistic, Anime. Standard sky remains available. The anime preset uses original pink cloud and petal artwork; the blood moon is part of the cubemap. The gallery in DV shows previews; actual selection is in the resource pack settings.

## v1.0.11 — Inventory backgrounds
The manual workflow now produces DoshirakVisuals.mcpack and DoshirakInventory.mcpack. Import both, enable the main pack, and put the Inventory Backgrounds pack ABOVE the main pack in the active resource-pack list. Select the sky in the main pack settings and the inventory background in the companion pack settings. Reopen your world after changing settings. All illustrated backgrounds are fully opaque; the transparent option retains the former 80% transparent purple glass. The main pack alone also defaults to transparent glass. The in-world DV menu provides a sky gallery and four inventory gallery categories (Neon, Art, Alya, Characters). It previews choices, not live subpack reloads. Illustrated backgrounds are original fan artwork or extracted from the previously approved DV design concepts. Classic and pocket inventory panels use the same selected background texture.

## v1.0.12 — Display settings
Optional DoshirakDisplay.mcpack is built with the other two packs. Enable it ABOVE DoshirakInventory and DoshirakVisuals. Choose any of 20 combined profiles in its gear/settings: 0, 25, 50, 75, or 100% background transparency; 25, 50, 75, or 100% background brightness (relative to the original art). The two percentages apply to the selected inventory background in classic and pocket UI via separate alpha and color variables; item sprites and border are not dimmed. For the already translucent glass texture the extra alpha multiplies its baked opacity. The Settings tab in DV shows the selected profile labels and directs the player to the native Minecraft video brightness slider. It does not change the world renderer or reload resource subpacks directly. This JSON UI global-variable integration needs in-game testing on the target Bedrock version. Disable the display pack to return to the normal settings.

## v1.0.13 — Touch menu fix
Replaced the DV HUD opener and all menu tab switches with explicit local native toggles, touch-first button mappings and direct view-state bindings. The open button is a sibling of the panel; hidden menu does not consume the game screen. Added a DV fallback in the in-world pause screen (not the title screen). Test HUD tap, tab selection, closing, normal movement, and pause fallback on Android. No game runtime test has been performed here.

## v1.0.14 — Isolate DV from gameplay input
Removed the custom interactive HUD entirely to prevent hotbar selection from opening the menu. All DV content is now hosted in the in-world pause screen, accessed through the orange DV button at its top left. Menu tabs use standard menu toggle controls, without global input interception or always-listening flags. The main menu is unchanged. This revision needs Android runtime verification; direct HUD access is temporarily disabled pending a reliable touch-specific solution.

## v1.0.15 — HUD only
Removed the DV pause-screen override entirely at the user's request. DV again lives only in the world HUD and follows native HUD visibility. All 11 switches are pointer-local, with view-scoped pressed mappings and no global input listening, input-scope bypass, or full-screen input panel. The DV opener is a direct sibling of the bound overlay. This is a new experimental touch-input attempt; game runtime testing on the user's Bedrock version is necessary.


## v1.0.16 — Experimental live settings overlay
Removed DV from HUD input. Enter a world and open normal Settings once to try the non-modal DV overlay. DV opens the gallery; MC returns to the native settings content. The world brightness control uses the native gamma option; inventory display and sky/gallery presets still require their pack settings. The overlay is intended to be hidden when covered by other screens. The world loading bar is reduced from 90% to 60% width. Device testing is required; if the overlay does not behave correctly, disable this version. No automatic build is triggered.


## v1.0.17 — Matching world loading background
World-loading and conversion screen variants reuse the main-menu DV background through the native screen background slot. The centered logo, modal and smaller progress bar remain unchanged. Device rendering still needs verification.


## v1.0.18 — PvP visuals
Original purple critical and enchanted hit particles; low purple normal fire (including world fire); first-person shield scale 68% (third person unchanged); purple enchantment glint; original labeled potion textures for drinkable, splash and lingering variants present in the native item atlas. Base no-effect potions share their bottle texture. Potion strength and duration still use the native tooltip. The PvP tab describes active effects; no live texture switching. Test on a supported client after importing. Potion labels: SP = moveSpeed; SL = moveSlowdown; HS = digSpeed; FT = digSlowdown; ST = damageBoost; HE = heal; DM = harm; JP = jump; NA = confusion; RG = regeneration; RE = resistance; FR = fireResistance; WB = waterBreathing; IV = invisibility; BL = blindness; NV = nightVision; HU = hunger; WK = weakness; PS = poison; WT = wither; HB = healthBoost; AB = absorption; SA = saturation; LV = levitation; TM = turtleMaster; SF = slowFall; WC = windCharged; WV = weaving; OO = oozing; IN = infested; IC = freezing.
