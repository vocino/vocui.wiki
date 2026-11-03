# API ledger

Every Blizzard name VocUI relies on, with its verification verdict on
the `forever` branch of the wow-ui-source mirror (procedure:
[API-Verification](API-Verification)). One row per name. A name whose verdict is `GONE` or
`unknown` never ships unguarded; the bare forms Blizzard moved into a
namespace live in `checks/deprecated-globals.txt` instead of here.

When a row changes, change the code first, the row second. Add a row
when the package comes to rely on a new name, in the same commit that
adds the name to `.luacheckrc`, and quote the verdict in the commit
body.

Seeded 2026-11-03 with the core scaffold's full API surface, verified
against the `forever` branch at Forever 1.60.1 (70755); the toc
interface for that build is 16001. `tools/check-build.sh` compares
the build recorded here against the mirror's current head; when it
reports a newer build, every row is re-verified ([API-Verification](API-Verification), "Build
currency") before code work continues.

| Name | forever |
| --- | --- |
| `Settings.RegisterVerticalLayoutCategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.RegisterVerticalLayoutSubcategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.RegisterAddOnCategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.OpenToCategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `CreateSettingsListSectionHeaderInitializer` | used, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_SettingControls.lua (undocumented; Blizzard calls it) |
| `CreateFrame` | bare (C-side global; Blizzard's Forever code calls it bare throughout) |
| `PlaySound` | ok, Lua: Interface/AddOns/Blizzard_SharedXML/Mainline/Sound.lua |
| `SOUNDKIT.IG_MAINMENU_OPTION_CHECKBOX_ON` | ok, = 856 |
| `SOUNDKIT.IG_MAINMENU_OPTION_CHECKBOX_OFF` | ok, = 857 |
| `SOUNDKIT.IG_MAINMENU_OPEN` | ok, = 850 |
| `SOUNDKIT.IG_MAINMENU_CLOSE` | ok, = 851 |

| `Settings.RegisterAddOnSetting` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.CreateCheckbox` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.CreateDropdown` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.CreateControlTextContainer` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `SettingsElementHierarchyMixin.SetParentInitializer` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_SettingControls.lua (child rows disable on their parent) |
| `C_AddOns.IsAddOnLoaded` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/AddOnsDocumentation.lua |
| `C_Container.GetContainerNumSlots` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua |
| `C_Container.GetContainerItemLink` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua |
| `C_Item.GetItemInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua (16th return is the setID) |
| `C_Item.GetItemInfoInstant` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_Item.GetDetailedItemLevelInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_Item.IsEquippableItem` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_Item.EquipItemByName` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_Item.GetItemUniquenessByID` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_Item.GetSetBonusesForSpecializationByItemID` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_Item.GetItemSetInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_PaperDollInfo.GetInventorySlotInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PaperDollInfoDocumentation.lua ("RangedSlot" is slot 18 on Forever) |
| `C_PaperDollInfo.GetMinItemLevel` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PaperDollInfoDocumentation.lua |
| `C_SpecializationInfo.GetSpecialization` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SpecializationInfoDocumentation.lua |
| `C_SpecializationInfo.GetSpecializationInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SpecializationInfoDocumentation.lua |
| `C_PetBattles.IsInBattle` | used, Lua: Interface/AddOns/Blizzard_ActionBarController/ActionBarController.lua calls it (no generated-doc entry) |
| `C_Timer.After` | bare (C-side namespace; Blizzard's Forever UI code calls it throughout) |
| `UnitClass` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua |
| `UnitLevel` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua |
| `UnitAffectingCombat` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua |
| `UnitIsDeadOrGhost` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua |
| `InCombatLockdown` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/RestrictedActionsDocumentation.lua |
| `GetAverageItemLevel` | bare (C-side global; Blizzard's Camelot PaperDollFrame.lua calls it bare) |
| `GetInventoryItemLink` | bare (C-side global; Blizzard's Camelot PaperDollFrame.lua calls it bare) |
| `GetTime` | bare (C-side global; Blizzard's Camelot UI code calls it bare) |
| `hooksecurefunc` | bare (Blizzard's Forever UI code calls it bare throughout) |
| `NUM_BAG_SLOTS` | ok, Lua: Interface/AddOns/Blizzard_FrameXMLBase/Constants.lua |
| `PaperDollFrame_SetItemLevel` | ok, Lua: Interface/AddOns/Blizzard_UIPanels_Game/Camelot/PaperDollFrame.lua |
| `SOUNDKIT.IG_QUEST_LIST_COMPLETE` | ok, = 878, Interface/AddOns/Blizzard_SharedXML/Mainline/SoundKitConstants.lua |
| `SOUNDKIT.UI_AUTO_QUEST_COMPLETE` | ok, = 23404, same file |
| `SOUNDKIT.UI_WORLDQUEST_COMPLETE` | ok, = 73277, same file |
| `Enum.ItemQuality.Poor` / `Enum.ItemQuality.Heirloom` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemQualitiesDocumentation.lua (= 0 / = 7) |

Events the gear module registers, all documented on the Forever
branch: `BAG_UPDATE_DELAYED` (ContainerDocumentation.lua),
`GET_ITEM_INFO_RECEIVED` (ItemDocumentation.lua), `PLAYER_LEVEL_UP`,
`PLAYER_REGEN_ENABLED`, and `PLAYER_SPECIALIZATION_CHANGED`
(UnitDocumentation.lua).

Third-party guests (not Blizzard names; verified against the
addon's own Forever-install source, finding recorded here and in the
code comments naming the version checked):

| Name | forever |
| --- | --- |
| `Syndicator.API.IsReady` | used, installed Syndicator 289: API/Main.lua, Tracking/Initialize.lua sets Tracking.isReady |
| `Syndicator.API.IsBagEventPending` | used, same source: reads BagCache.isUpdatePending |
| `Syndicator.API.GetCurrentCharacter` | used, same source: reads BagCache.currentCharacter |
| `Syndicator.API.GetByCharacterFullName` | used, same source: reads SYNDICATOR_DATA.Characters; bags[1..5] are Backpack, Bag_1..Bag_4 per Core/Constants.lua AllBagIndexes; slots carry itemLink per Tracking/BagCache.lua GetInfo |
| `Auctionator.API.v1.GetAuctionPriceByItemLink` | used, installed Auctionator 341: Source/API/v1/README.md marks the v1 surface stable, GetAuctionPrice.lua, callerID first, ComposeError on misuse |
| `Auctionator.API.v1.GetVendorPriceByItemLink` | used, same source: GetVendorPrice.lua, reads AUCTIONATOR_VENDOR_PRICE_CACHE |

`GameTooltip`, `Settings`, `SettingsPanel`, and `SOUNDKIT` are the
global frames and tables the rows above hang off; they are part of
Blizzard's UI in the Forever client and are read presence-gated like
everything else in `.luacheckrc`.
