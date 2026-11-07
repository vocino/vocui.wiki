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
against the `forever` branch at Forever 1.60.1 (70840); the toc
interface for that build is 16001. `tools/check-build.sh` compares
the build recorded here against the mirror's current head; when it
reports a newer build, every row is re-verified ([API-Verification](API-Verification), "Build
currency") before code work continues. Re-verified 2026-11-04 at (70790): the inter-build diff touches only BattleNet whisper handling, unread by this package, and every row below still resolves there. Re-verified 2026-11-07 at (70840): the inter-build diff touches only BattleNet whisper handling, the chat edit box, social toasts, glue character select, and subscription UI, unread by this package, and every row below still resolves there. Re-verified 2026-11-07 at (70862): the inter-build diff touches only Barbershop UI, gamepad utilities, and version.txt, unread by this package, and every row below still resolves there.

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
| `Settings.CreateSlider` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.CreateSliderOptions` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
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

Names the xp module adds, verified against the Forever branch at
1.60.1 (70755), re-verified at (70790), in the same pass as the code that reads them:

| Name | forever |
| --- | --- |
| `UnitXP`, `UnitXPMax`, `UnitGUID` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua |
| `GetXPExhaustion`, `IsXPUserDisabled` | bare (C-side globals; Blizzard's Shared ExpBar.lua calls them bare) |
| `IsInInstance` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/InstanceDocumentation.lua |
| `GetQuestLogRewardXP` | bare (Mainline QuestInfo.lua calls it bare; the Vanilla copy has the call commented out, so the scan is presence-gated) |
| `UIParent` | ok, Lua: Interface/AddOns/Blizzard_UIParent/UIParent.lua |
| `StatusTrackingBarManager` | used, XML: Interface/AddOns/Blizzard_StatusTrackingBar/Mainline/StatusTrackingBar.xml (frame parented to UIParent; Camelot ships no manager of its own, so every read is presence-gated with constant fallbacks) |
| `STATUS_BAR_CONTAINER_WIDTH`, `STATUS_BAR_NUM_SEGMENTS`, `STATUS_BAR_SIZE_ADJUSTMENT`, `EXHAUSTION_TICK_OFFSET_Y` | ok, Lua: Interface/AddOns/Blizzard_StatusTrackingBar/Camelot/StatusTrackingBarConstants.lua (= 1192, 20, 3, 0) |
| `MAX_REPUTATION_REACTION` | ok, Lua: Interface/AddOns/Blizzard_UIPanels_Game/Camelot/ReputationFrame.lua (= 8) |
| `EventRegistry` | used, Lua: Interface/AddOns/Blizzard_SharedXMLBase/GlobalCallbackRegistry.lua (defined there; Shared EditModeManager.lua triggers `EditMode.Enter`/`EditMode.Exit` through it) |
| `GradualAnimatedStatusBarTemplate` | used, XML: Interface/AddOns/Blizzard_FrameXMLBase/GradualAnimatedStatusBar.xml (virtual StatusBar; a plain bar is the fallback) |
| `StatusBarDividerTemplate` | used, XML: Interface/AddOns/Blizzard_StatusTrackingBar/Mainline/StatusTrackingBarTemplate.xml (virtual frame; a hand-built frame is the fallback) |
| `C_QuestLog.GetNumQuestLogEntries`, `.GetInfo`, `.ReadyForTurnIn`, `.GetSelectedQuest`, `.SetSelectedQuest` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/QuestLogDocumentation.lua |
| `C_Reputation.GetWatchedFactionData`, `.GetFactionDataByID`, `.GetNumFactions`, `.GetFactionDataByIndex`, `.IsFactionParagonForCurrentPlayer`, `.GetFactionParagonInfo`, `.IsMajorFaction` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ReputationInfoDocumentation.lua |
| `C_MajorFactions.GetMajorFactionData`, `.HasMaximumRenown` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MajorFactionsDocumentation.lua |
| `C_GossipInfo.GetFriendshipReputation`, `.GetFriendshipReputationRanks` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/GossipInfoDocumentation.lua |
| `C_PvP.IsWarModeDesired`, `.GetWarModeRewardBonus` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PvpInfoDocumentation.lua |
| `C_UnitAuras.GetPlayerAuraBySpellID` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitAuraDocumentation.lua |
| `C_UnitAuras.GetAuraDataBySpellName` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitAuraDocumentation.lua |
| `canaccessvalue` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/FrameScriptDocumentation.lua (true when the caller may operate on the value; guards AuraData.expirationTime compare and arithmetic) |
| `C_Timer.NewTicker` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UITimerDocumentation.lua |
| `GetMaxLevelForLatestExpansion`, `GetMaxLevelForPlayerExpansion`, `IsTrialAccount` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ExpansionDocumentation.lua |
| `GetMaxPlayerLevel` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ExpansionDocumentation.lua |
| `PlayerIsTimerunning` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PlayerScriptDocumentation.lua |
| `ShouldRestedXpBarDisplayWhenOverflowing` | ok, Lua: Interface/AddOns/Blizzard_StatusTrackingBar/Mainline/StatusTrackingBarConstants.lua and the Camelot twin |
| `UIFrameFadeIn`, `UIFrameFadeOut` | ok, Lua: Interface/AddOns/Blizzard_SharedXMLBase/FrameUtil.lua |

Events the xp module registers, all documented on the Forever
branch: `PLAYER_XP_UPDATE`, `PLAYER_MAX_LEVEL_UPDATE`,
`PLAYER_UPDATE_RESTING`, `UPDATE_EXHAUSTION`,
`PLAYER_REGEN_DISABLED` (UnitDocumentation.lua), `QUEST_LOG_UPDATE`,
`QUEST_TURNED_IN`, `QUEST_ACCEPTED`, `QUEST_REMOVED`,
`QUEST_COMPLETE` (QuestLogDocumentation.lua), `UPDATE_FACTION`,
`FACTION_STANDING_CHANGED` (ReputationInfoDocumentation.lua),
`MAJOR_FACTION_RENOWN_LEVEL_CHANGED` (MajorFactionsDocumentation.lua),
`UNIT_AURA` (UnitAuraDocumentation.lua).

Names the bars module adds, verified against the Forever branch at
1.60.1 (70790), in the same pass as the code that reads them:

| Name | forever |
| --- | --- |
| `CooldownViewerBuffBarItemMixin.RefreshCooldownInfo` | ok, Lua: Interface/AddOns/Blizzard_CooldownViewer/CooldownViewer.lua (global mixin; the buff-bar item's per-frame update, hooked with hooksecurefunc to re-anchor the bar fill) |
| `CooldownViewerEssentialItemMixin.RefreshLayout` | ok, Lua: Interface/AddOns/Blizzard_CooldownViewer/CooldownViewer.lua (global mixin; the essential icons layout, hooked with hooksecurefunc to re-anchor the strip centered) |
| `CooldownViewerUtilityItemMixin.RefreshLayout` | ok, Lua: Interface/AddOns/Blizzard_CooldownViewer/CooldownViewer.lua (global mixin; the utility icons layout, hooked with hooksecurefunc to re-anchor the strip centered) |
| `CooldownViewerBuffIconItemMixin.RefreshLayout` | ok, Lua: Interface/AddOns/Blizzard_CooldownViewer/CooldownViewer.lua (global mixin; the tracked-buff icons layout, hooked with hooksecurefunc to re-anchor the strip centered) |
| `CreateMacro`, `EditMacro`, `GetMacroInfo`, `GetNumMacros` | bare (C-side globals; Blizzard's Forever MacroUI calls them bare: Interface/AddOns/Blizzard_MacroUI/Blizzard_MacroUI.lua, Blizzard_MacroIconSelector.lua) |
| `C_Item.GetItemSpell` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `Constants.MacroConsts.MAX_ACCOUNT_MACROS` / `.MAX_CHARACTER_MACROS` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MacroConstantsDocumentation.lua (= 120 / = 30) |
| `Enum.ItemClass.Consumable`, `Enum.ItemConsumableSubclass` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemConstantsDocumentation.lua (Consumable = 0; Potion = 1, Fooddrink = 5) |
| `CreateSettingsButtonInitializer` | used, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_SettingControls.lua (Blizzard's own settings button control over `SettingButtonControlTemplate`; the core settings service builds action rows through it, so the control vocabulary stays in `core/` exactly once) |

Events the bars module registers: `ADDON_LOADED`, the client-load event the core loader already registers in `core/Main.lua`; the macro bag set `BAG_UPDATE_DELAYED` (ContainerDocumentation.lua), `GET_ITEM_INFO_RECEIVED` (ItemDocumentation.lua), `PLAYER_LEVEL_UP` and `PLAYER_REGEN_ENABLED` (UnitDocumentation.lua), `PLAYER_ENTERING_WORLD` (SystemDocumentation.lua).

Names the vendor module adds, verified against the Forever branch at
1.60.1 (70755), re-verified at (70790), in the same pass as the code that reads them:

| Name | forever |
| --- | --- |
| `MERCHANT_SHOW` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MerchantFrameDocumentation.lua (SynchronousEvent) |
| `C_MerchantFrame.SellAllJunkItems`, `.GetNumJunkItems`, `.IsSellAllJunkEnabled` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MerchantFrameDocumentation.lua (the Mainline merchant UI calls the bulk sale from its Sell Junk button, enabled on `GetNumJunkItems() > 0`; the family addon VocVendor runs the same call live on the Forever client) |
| `MERCHANT_CLOSED` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MerchantFrameDocumentation.lua (SynchronousEvent; drops the surplus open flag) |
| `C_Container.UseContainerItem` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua (the client's use-at-merchant call; the confirmed sale rechecks the open flag and the slot contents before every slot) |
| `StaticPopup_Show` | bare (C-side global; Blizzard's Forever UI calls it bare: Interface/AddOns/Blizzard_CooldownViewer/CooldownViewerSettings.lua, Interface/AddOns/Blizzard_ActionBar/Shared/SpellFlyout.lua, Interface/AddOns/Blizzard_FrameXML/Mainline/InstanceAbandon.lua) |
| `StaticPopupDialogs` | used, Lua: Interface/AddOns/Blizzard_StaticPopup/StaticPopup.lua (Blizzard's dialog table; read for the shipped GENERIC_CONFIRMATION entry, never written) |
| `C_Container.GetContainerItemInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua (returns the ContainerItemInfo struct: quality, stackCount, hasNoValue, hyperlink, itemID) |
| `GetMoney`, `IsInGuild` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PlayerScriptDocumentation.lua |
| `GetRepairAllCost`, `RepairAllItems`, `CanMerchantRepair`, `CanGuildBankRepair` | bare (C-side globals; Blizzard's own merchant UI in Vanilla and Mainline MerchantFrame.lua/xml calls them bare, including the guild-funds variant) |
| `SELL_PRICE` | used, Lua: Interface/AddOns/Blizzard_GameTooltip/Mainline/GameTooltip.lua formats it into the native sell-price tooltip line; read presence-gated for the tooltip dedupe scan |

Tooltip hooks, all through `hooksecurefunc` (already in the
allowlist) onto methods Blizzard's own UI calls on the Forever
branch: `GameTooltip:SetBagItem` (Camelot BankFrame, Mainline
ContainerFrame), `GameTooltip:SetInventoryItem` (BankFrame),
`GameTooltip:SetHyperlink` (DressUpFrames, GroupLootFrame, ItemRef).
Line scan reads through `GetLeftLine`/`NumLines`, both used in
Mainline GameTooltip.lua. No `TooltipDataProcessor` exists on the
Forever branch (no such file in the tree), so the modern post-call
route is out and the classic setter hooks are the whole design.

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
| `Baganator.API.RegisterUpgradePlugin` | used, installed Baganator 839: API/Main.lua, callback(itemLink) true/false/nil; re-registering overwrites our own id |
| `Baganator.API.RegisterJunkPlugin` | used, installed Baganator 839: API/Main.lua, callback(bagID, slotID, itemID, itemLink) true/false; display only |

`GameTooltip`, `Settings`, `SettingsPanel`, and `SOUNDKIT` are the
global frames and tables the rows above hang off; they are part of
Blizzard's UI in the Forever client and are read presence-gated like
everything else in `.luacheckrc`.

Names the map module adds, verified against the Forever branch at
1.60.1 (70840), in the same pass as the code that reads them:

| Name | forever |
| --- | --- |
| `Minimap` | used, XML: Interface/AddOns/Blizzard_Minimap/Mainline/Minimap.xml (the global minimap frame; Blizzard_Minimap.toc loads that file on camelot with no exclusion, and every read is presence-gated with a UIParent fallback) |

Names the chat module adds, verified against the Forever branch at
1.60.1 (70840), in the same pass as the code that reads them:

| Name | forever |
| --- | --- |
| `C_ChatInfo.SendChatMessage` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ChatInfoDocumentation.lua (message, chatType?, languageID?, target?; the stock edit box, slash commands, and replacement chat frames all send through it; the bare `SendChatMessage` global is only Blizzard's loadDeprecationFallbacks shim over the same function, so the 2007 global hook could not intercept typed chat) |
