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
against the `forever` branch at Forever 1.60.1 (71309); the toc
interface for that build is 16001. `tools/check-build.sh` compares
the build recorded here against the mirror's current head; when it
reports a newer build, every row is re-verified ([API-Verification](API-Verification), "Build
currency") before code work continues. Re-verified 2026-11-04 at (70790): the inter-build diff touches only BattleNet whisper handling, unread by this package, and every row below still resolves there. Re-verified 2026-11-07 at (70840): the inter-build diff touches only BattleNet whisper handling, the chat edit box, social toasts, glue character select, and subscription UI, unread by this package, and every row below still resolves there. Re-verified 2026-11-07 at (70862): the inter-build diff touches only Barbershop UI, gamepad utilities, and version.txt, unread by this package, and every row below still resolves there. Re-verified 2026-12-08 at (71309): the inter-build diff touches only generated API docs, tutorials, professions templates, unit frames, transmog, mail, LFG, glue, collections, barbershop, world map, quest navigation, and settings; the one ledger-cited file (TradeSkillUIDocumentation.lua) gains only an additive function, and every row below still resolves there. Re-verified 2026-12-09 at (71346): the inter-build diff touches only EditMode (6 files, +37/-5: ViewRaidSize gains Twenty, new Camelot EditModeSettingDisplayInfoOverrides, raid-preview Twenty handling in Shared EditModeManager) plus version stamps, unread by this package, and every row below still resolves there.

| Name | forever |
| --- | --- |
| `Settings.RegisterVerticalLayoutCategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.RegisterVerticalLayoutSubcategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.RegisterAddOnCategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `Settings.OpenToCategory` | ok, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua |
| `CreateSettingsListSectionHeaderInitializer` | used, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_SettingControls.lua (undocumented; Blizzard calls it) |
| `CreateFrame` | bare (C-side global; Blizzard's Forever code calls it bare throughout) |
| `canaccessvalue` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/FrameScriptDocumentation.lua |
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
| `CreateSettingsButtonInitializer` | used, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_SettingControls.lua (Blizzard's own settings button control over `SettingButtonControlTemplate`; the core settings service builds action rows through it, so the control vocabulary stays in `core/` exactly once) |
| `Settings.CreateElementInitializer` | used, Lua: Interface/AddOns/Blizzard_Settings_Shared/Blizzard_Settings.lua (Blizzard's own header factory builds through it; the root status rows use VocUI's `VocUIStatusRowTemplate` (`core/StatusRow.xml`, inheriting the native `SettingsListElementTemplate` unchanged with the control-row size only) with name-only data and no control attached, so the engine still owns font, size, hover, and tooltip; the bare template carries no `<Size>` in Blizzard_SettingControls.xml, so its frames get a zero extent and never paint) |
`GameTooltip`, `Settings`, `SettingsPanel`, and `SOUNDKIT` are the
global frames and tables the rows above hang off; they are part of
Blizzard's UI in the Forever client and are read presence-gated like everything else in `.luacheckrc`.

Names the drawer module adds, verified against the Forever branch at
1.60.1 (71309), in the same pass as the code that reads them. Every
row is read presence-gated; rows without a doc entry carry a shape test
instead of a signature.

| Name | forever |
| --- | --- |
| `C_Spell.GetSpellName`, `.GetSpellTexture`, `.GetSpellInfo`, `.GetSpellSubtext`, `.RequestLoadSpellData`, `.IsSpellDataCached`, `.GetSpellCooldown`, `.GetSpellCharges` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SpellDocumentation.lua |
| `C_Item.GetItemIDForItemInfo`, `.GetItemNameByID`, `.GetItemIconByID`, `.RequestLoadItemDataByID`, `.GetItemCount`, `.IsItemDataCachedByID`, `.GetItemInfoInstant`, `.GetItemInfo`, `.GetItemCooldown` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_MountJournal.GetMountInfoByID`, `.SummonByID` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MountJournalDocumentation.lua |
| `C_SpellBook.FindSpellOverrideByID`, `.IsSpellKnown`, `.GetSpellBookItemType` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SpellBookDocumentation.lua |
| `C_Container.GetItemCooldown` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua |
| `C_TradeSkillUI.GetItemCraftedQualityByItemInfo`, `.GetItemReagentQualityByItemInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/TradeSkillUIDocumentation.lua |
| `C_CVar.GetCVarBool` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/CVarDocumentation.lua |
| `GetMacroBody`, `GetMacroInfo`, `GetMacroIndexByName`, `EditMacro`, `GetNumMacros`, `GetCurrentKeyBoardFocus` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UIMacrosDocumentation.lua |
| `MAX_ACCOUNT_MACROS`, `MAX_CHARACTER_MACROS` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MacroConstantsDocumentation.lua |
| `GetSpellBookItemInfo` | GONE in Forever: a doc row exists in SpellBookDocumentation.lua but the name is not in the Forever flavor; the Parse fallback that used it is removed, C_SpellBook only |
| `InCombatLockdown` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/RestrictedActionsDocumentation.lua |
| `ACTIVE_TALENT_GROUP_CHANGED` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SpecializationInfoDocumentation.lua (drawer CONSTANT_EVENTS; registered through the C_EventUtils.IsEventValid guard shared with consumables Scan) |
| `IsControlKeyDown` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/InputDocumentation.lua |
| `GetCursorInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/GameCursorDocumentation.lua |
| `GetCursorPosition` | used, Lua: Blizzard's own chat and bag code calls it bare (Interface/AddOns/Blizzard_ChatFrameBase/Shared/FloatingChatFrame.lua, Interface/AddOns/Blizzard_ChatFrameBase/Mainline/ChatFrameUtilOverrides.lua, Interface/AddOns/Blizzard_ChatFrameBase/Shared/ChatConfigFrame.lua) |
| `ClearCursor` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/GameCursorDocumentation.lua |
| `C_PetJournal.GetPetInfoByPetID`, `.FindPetIDByName`, `.GetPetInfoBySpeciesID` | used, Lua: Blizzard's own UI calls all three on this branch (Interface/AddOns/Blizzard_FrameXML/Camelot/FloatingPetBattleTooltip.lua, Interface/AddOns/Blizzard_ChatFrameBase/Shared/SlashCommands.lua, Interface/AddOns/Blizzard_UIPanels_Game/Camelot/DressUpFrames.lua) |
| `C_ToyBox.GetToyInfo` | used, Lua: Blizzard's alert system calls it on this branch (Interface/AddOns/Blizzard_FrameXML/Mainline/AlertFrameSystems.lua) |
| `TooltipDataProcessor.AddTooltipPostCall` | used, Lua: Blizzard's own tooltip handler registers through it (Interface/AddOns/Blizzard_SharedXMLGame/Tooltip/TooltipDataHandler.lua) |
| `Enum.TooltipDataType` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/TooltipInfoSharedDocumentation.lua |
| `GameTooltip:SetSpellByID`, `:SetItemByID` | used, Lua: Blizzard's own bars call both (Interface/AddOns/Blizzard_ActionBar/Shared/MultiCastActionBarFrame.lua, Interface/AddOns/Blizzard_ActionBar/Shared/SpellFlyout.lua); every drawer call presence-checks the method first |
| `GameTooltip:SetToyByItemID` | used, Lua: Blizzard's tooltip handler dispatches through it (Interface/AddOns/Blizzard_SharedXMLGame/Tooltip/TooltipDataHandler.lua); called only for items `C_ToyBox.GetToyInfo` recognizes |
| `GameTooltip:AddLine`, `:AddDoubleLine`, `:SetOwner`, `:SetText`, `:Show`, `:Hide` | used, Lua: throughout Blizzard's tooltip code (Interface/AddOns/Blizzard_SharedXML/Tooltip/SharedTooltipTemplates.lua calls `tooltip:AddLine`) |
| `MacroFrame`, `MacroFrameText`, `MacroSaveButton`, `MacroFrame_LoadUI` | used, Lua: Blizzard's own macro UI defines and references them (Interface/AddOns/Blizzard_MacroUI/Blizzard_MacroUI_Bootstrap.lua, Interface/AddOns/Blizzard_MacroUI/Blizzard_MacroUI.xml) |
| `DeleteMacro`, `GetActionInfo` | used, Lua: Blizzard's macro UI and action bars call both (Interface/AddOns/Blizzard_MacroUI/Blizzard_MacroUI.lua, Interface/AddOns/Blizzard_ActionBar/Shared/ActionButton.lua) |
| `GetProfessions` | used, Lua: Blizzard's world map calls it on this branch (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/WorldMapFrame.lua); the profession branch stays presence-gated on it |
| `SecureActionButtonTemplate` | ok, Lua: Interface/AddOns/Blizzard_FrameXML/SecureTemplates.xml (the secure buttons inherit it directly, with Blizzard's own visuals) |
| `SecureHandlerClickTemplate`, `SecureHandlerStateTemplate`, `SecureHandlerMouseUpDownTemplate`, `SecureHandlerShowHideTemplate` | unknown: no row in this mirror snapshot. The whole secure subsystem builds inside one pcall and degrades to no drawers without them; installed Plumber 1.9.7 exercises the same four templates on this client |
| `InsecureMouseClicksPropagatorTemplate`, `InsecureMouseMotionPropagatorTemplate` | ok, Lua: Interface/AddOns/Blizzard_FrameXML/SecureTemplatesBase.xml (the flyout root inherits both so open drawers never swallow clicks) |
| `CooldownFrameTemplate`, `CooldownFrame:SetCooldown`, `:Clear`, `:SetHideCountdownNumbers` | ok, Lua: Interface/AddOns/Blizzard_ActionBar/Mainline/ActionButtonTemplate.xml; documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/FrameAPICooldownDocumentation.lua |
| `UI-HUD-ActionBar-IconFrame`, `-Down`, `-Mouseover` atlases | used, Lua: Blizzard's own action buttons wear them (Interface/AddOns/Blizzard_ActionBar/Mainline/ActionButtonTemplate.xml) |
| `NumberFontNormal`, `NumberFontNormalSmall` | used, Lua: Blizzard's own action buttons label counts with them (Interface/AddOns/Blizzard_ActionBar/Mainline/ActionButtonTemplate.xml) |
| `TooltipBackdropTemplate` | used, Lua: Blizzard's own frames wear it (Interface/AddOns/Blizzard_BuffFrame/BuffFrame.xml, Interface/AddOns/Blizzard_UIPanels_Game/Camelot/FloatingChatFrame.xml) |
| `GameTooltipHeaderText`, `GameTooltipText` (font objects) | used, Lua: the native tooltip's own text fonts (Interface/AddOns/Blizzard_SharedXML/SharedTooltipTemplates.xml: SharedTooltipTemplate sets line 1 to GameTooltipHeaderText and later lines to GameTooltipText, at frameStrata TOOLTIP on the same TooltipBackdropTemplate NineSlice; the pinned XP panel copies that chrome) |
| `GetProfessionInfo` | unknown: no doc row and no Blizzard call site in this mirror snapshot. Called only presence-gated inside pcall, and a headless test pins the call shape; professions without it read unusable instead of erroring |
| `MacroFrame.SelectMacro` | unknown: no call site in this mirror snapshot. Hooked only when the method exists; selection changes otherwise arrive through `UPDATE_MACROS` |

Names the consumables module adds, verified against the Forever branch at
1.60.1 (71309), in the same pass as the code that reads them. Every
row is read presence-gated; `unknown` rows degrade instead of
erroring where the client lacks them.

| Name | forever |
| --- | --- |
| `CreateMacro` | used, Lua: Blizzard's own macro UI creates through it (Interface/AddOns/Blizzard_MacroUI/Blizzard_MacroIconSelector.lua:109) |
| `C_Item.GetItemSpell` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `C_Map.GetBestMapForUnit` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MapDocumentation.lua |
| `C_SkillInfo.GetNumSkillLines`, `.GetSkillLineInfoByID` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SkillInfoDocumentation.lua |
| `GetNumSkillLines`, `GetSkillLineInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SkillInfoDocumentation.lua; the First Aid fallback reads both presence-gated (Blizzard's own skills frame calls both: Interface/AddOns/Blizzard_UIPanels_Game/Camelot/SkillsFrame.lua) |
| `UnitClass` | used, Lua: Blizzard's paper doll reads the player's class through it (Interface/AddOns/Blizzard_UIPanels_Game/Camelot/PaperDollFrame.lua:494) |
| `UnitLevel` | used, Lua: Blizzard's paper doll reads the player's level through it (Interface/AddOns/Blizzard_UIPanels_Game/Camelot/PaperDollFrame.lua:502) |
| `UnitFactionGroup` | used, Lua: Blizzard's character frame branches on it (Interface/AddOns/Blizzard_UIPanels_Game/Camelot/CharacterFrame.lua:162) |
| `GetInventoryItemID` | used, Lua: Blizzard's equipment manager reads slots through it (Interface/AddOns/Blizzard_FrameXML/Mainline/EquipmentManager.lua:82) |
| `GetBuildInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/BuildDocumentation.lua (Blizzard's glue login calls it: Interface/AddOns/Blizzard_GlueXML/Mainline/AccountLogin.lua) |
| `WOW_PROJECT_ID`, `WOW_PROJECT_MAINLINE` | used, Lua: Blizzard's chat code compares them (Interface/AddOns/Blizzard_BNet/Mainline/BNet.lua) |
| `IsInInstance` | used, Lua: Blizzard's battlefield map branches on it (Interface/AddOns/Blizzard_BattlefieldMap/Classic/Blizzard_BattlefieldMap_Bootstrap.lua:4) |
| `Enum.SpellBookSpellBank` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SpellBookConstantsDocumentation.lua (Player = 0) |
| `C_AddOns.IsAddOnLoaded` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/AddOnsDocumentation.lua |
| `C_EventUtils.IsEventValid` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/EventUtilsDocumentation.lua |

Names the xp module adds, verified against the Forever branch at
1.60.1 (71346), in the same pass as the code that reads them. Every
row is read presence-gated; rows without a doc entry carry a shape
test instead of a signature.

| Name | forever |
| --- | --- |
| `C_ChatInfo.SendChatMessage` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ChatInfoDocumentation.lua |
| `IsInGuild` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PlayerScriptDocumentation.lua |
| `IsInGroup` | used, Lua: Blizzard's own cooldown broadcaster picks a channel through it (Interface/AddOns/Blizzard_CooldownBroadcaster/Blizzard_CooldownBroadcaster.lua) |
| `LE_PARTY_CATEGORY_HOME`, `LE_PARTY_CATEGORY_INSTANCE` | used, Lua: Blizzard's quest session checks the home party through them (Interface/AddOns/Blizzard_FrameXML/QuestSession.lua:285) |
| `C_QuestLog.GetNumQuestLogEntries`, `.GetInfo`, `.ReadyForTurnIn`, `.GetSelectedQuest`, `.SetSelectedQuest` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/QuestLogDocumentation.lua |
| `GetQuestLogRewardXP` | used, Lua: Blizzard's own quest info reads the selected reward through it (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/QuestInfo.lua:636) |
| `C_UnitAuras.GetPlayerAuraBySpellID`, `.GetAuraDataBySpellName` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitAuraDocumentation.lua |
| `C_Container.GetContainerNumSlots`, `.GetContainerItemLink` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua |
| `C_Item.GetItemInfoInstant` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ItemDocumentation.lua |
| `NUM_BAG_SLOTS` | used, Lua: Blizzard's frame constants define it (Interface/AddOns/Blizzard_FrameXMLBase/Constants.lua:168) |
| `C_PvP.IsActiveBattlefield` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PvpInfoDocumentation.lua |
| `C_CurrencyInfo.GetCurrencyInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/CurrencyInfoDocumentation.lua |
| `C_Reputation.GetWatchedFactionData`, `.GetFactionDataByID`, `.GetNumFactions`, `.GetFactionDataByIndex`, `.IsMajorFaction`, `.IsFactionParagonForCurrentPlayer`, `.GetFactionParagonInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ReputationInfoDocumentation.lua |
| `C_MajorFactions.GetMajorFactionData`, `.HasMaximumRenown`, `.GetMajorFactionProgressionInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MajorFactionsDocumentation.lua |
| `C_GossipInfo.GetFriendshipReputation`, `.GetFriendshipReputationRanks` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/GossipInfoDocumentation.lua |
| `MAX_REPUTATION_REACTION` | used, Lua: Blizzard's own reputation frame defines it (Interface/AddOns/Blizzard_UIPanels_Game/Camelot/ReputationFrame.lua:5) |
| `GetMaxLevelForPlayerExpansion`, `GetMaxPlayerLevel` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ExpansionDocumentation.lua, Interface/AddOns/Blizzard_APIDocumentationGenerated/PlayerScriptDocumentation.lua |
| `UnitXP`, `UnitXPMax`, `UnitLevel`, `UnitGUID`, `UnitAffectingCombat` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua |
| `IsXPUserDisabled`, `GetXPExhaustion` | used, Lua: Blizzard's own XP bar reads both (Interface/AddOns/Blizzard_StatusTrackingBar/Shared/ExpBar.lua:128,135) |
| `ShouldRestedXpBarDisplayWhenOverflowing` | used, Lua: defined in the status bar constants and read by the native bar (Interface/AddOns/Blizzard_StatusTrackingBar/Camelot/StatusTrackingBarConstants.lua:17, Interface/AddOns/Blizzard_StatusTrackingBar/Shared/ExpBar.lua:151) |
| `IsMouseButtonDown` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/InputDocumentation.lua |
| `GetTime` | used, Lua: Blizzard's own chat frame reads it pervasively (Interface/AddOns/Blizzard_ChatFrameBase/Mainline/ChatFrameOverrides.lua) |
| `UIFrameFadeIn`, `UIFrameFadeOut` | used, Lua: defined in Blizzard's frame utilities (Interface/AddOns/Blizzard_SharedXMLBase/FrameUtil.lua) |
| `C_Timer.After`, `.NewTicker` | used, Lua: Blizzard's own function utilities schedule through After (Interface/AddOns/Blizzard_SharedXMLBase/FunctionUtil.lua) |
| `EventRegistry`, `EditMode.Enter`, `EditMode.Exit` | used, Lua: the global registry is created in the callback registry (Interface/AddOns/Blizzard_SharedXMLBase/GlobalCallbackRegistry.lua:1); the triggers fire from the edit-mode manager (Interface/AddOns/Blizzard_EditMode/Shared/EditModeManager.lua) |
| `StatusTrackingBarManager` | used, Lua: the native status bar cluster (Interface/AddOns/Blizzard_StatusTrackingBar/Mainline/StatusTrackingBar.xml) |
| `STATUS_BAR_CONTAINER_WIDTH`, `STATUS_BAR_NUM_SEGMENTS`, `STATUS_BAR_SIZE_ADJUSTMENT`, `EXHAUSTION_TICK_OFFSET_Y` | used, Lua: the Camelot status bar constants define them (Interface/AddOns/Blizzard_StatusTrackingBar/Camelot/StatusTrackingBarConstants.lua) |
| `GradualAnimatedStatusBarTemplate` | used, Lua: the animated status bar template (Interface/AddOns/Blizzard_FrameXMLBase/GradualAnimatedStatusBar.xml) |
| `StatusBarDividerTemplate` | used, Lua: the divider frames in the status bar template (Interface/AddOns/Blizzard_StatusTrackingBar/Mainline/StatusTrackingBarTemplate.xml) |
| `TextStatusBarText` | used, Lua: the native status bar text face (Interface/AddOns/Blizzard_Fonts_Shared/Mainline/GameFontStyles.xml:69), with a small-face fallback where a client lacks it |

Names the ammo module adds, verified against the Forever branch at
1.60.1 (71346), in the same pass as the code that reads them. Every
row is read presence-gated; rows without a doc entry carry a shape
test instead of a signature.

| Name | forever |
| --- | --- |
| `MERCHANT_SHOW` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MerchantFrameDocumentation.lua (C_MerchantFrame events, LiteralName MERCHANT_SHOW) |
| `GetMoney` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/PlayerScriptDocumentation.lua |
| `C_Container.GetContainerNumFreeSlots` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua (returns numFreeSlots and bagFamily for a bag index) |
| `C_Container.ContainerIDToInventoryID` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua; used: Blizzard's own container and bank code maps bag indexes to inventory slots through it (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/ContainerFrame.lua:109,1931,2081, Interface/AddOns/Blizzard_UIPanels_Game/Vanilla/BankFrame.lua:139). Quiver identity comes from the documented enums (ItemConstantsDocumentation.lua: ItemClass Quiver is 11, ItemQuiverSubclass Quiver is 2, Ammopouch is 3), read off the worn bag item through the already-verified GetItemInfo classID and subclassID returns |
| `C_Container.GetContainerItemInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/ContainerDocumentation.lua (ContainerItemInfo: hyperlink, stackCount); used: Blizzard's own container frame reads every slot through it (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/ContainerFrame.lua:426,582,1196). The ammo top-up reads the hyperlink and stackCount off each quiver or pouch slot |
| `C_MerchantFrame.GetItemInfo` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/MerchantFrameDocumentation.lua (MerchantItemInfo: price, stackCount, numAvailable, isPurchasable, isUsable, hasExtendedCost, currencyID); used: the Mainline merchant update reads the row through it and never the bare form (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/MerchantFrame.lua:290,715). The scan reads this table first and the bare form only where a client lacks the namespace |
| `GetMerchantNumItems` | used, Lua: Blizzard's own merchant update reads the count bare (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/MerchantFrame.lua:253,278) |
| `GetMerchantItemInfo` | GONE in Forever: the Mainline merchant update never calls it (it reads C_MerchantFrame.GetItemInfo above), and a live client exposes no such global to addons (confirmed in game: the scan's bare read finds nothing while the namespaced read lists the stock). Kept as a guarded fallback for clients without the namespace, never relied on alone |
| `GetMerchantItemID` | used, Lua: the same update reads the id bare (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/MerchantFrame.lua:359) |
| `BuyMerchantItem` | used, Lua: clicks, splits, and confirmed purchases all buy bare (Interface/AddOns/Blizzard_UIPanels_Game/Mainline/MerchantFrame.lua:648,665,704,797,844,852); the quantity argument is a stack count (the split frame caps at GetMerchantItemMaxStack and passes its stack total) |
| `MerchantFrame` | used, Lua: Interface/AddOns/Blizzard_UIPanels_Game/Vanilla/MerchantFrame.xml:88 (the 336x444 ButtonFrameTemplate vendor window; the Fill Ammo button parents to it) |
| `UIPanelButtonTemplate` | used, Lua: Interface/AddOns/Blizzard_SharedXML/Mainline/SharedUIPanelTemplates.xml:315 (virtual, with the UIPanelButtonMixin; the Fill Ammo button inherits it) |

Names the crafting module adds, verified against the Forever branch at
1.60.1 (71346), in the same pass as the code that reads them. Every
row is read presence-gated; rows without a doc entry carry a shape
test instead of a signature. Merchant and bag names below are
already rowed (ammo, drawer); only the recipe-list names are new.

| Name | forever |
| --- | --- |
| `C_TradeSkillUI.GetRecipeSchematic`, `.GetCraftableCount` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/TradeSkillUIDocumentation.lua |
| `ProfessionsRecipeListRecipeMixin.SetCraftableCount`, `.OnEnter` | used, Lua: Blizzard's own recipe list paints each row's craftable count and hover through them (Interface/AddOns/Blizzard_ProfessionsTemplates/Blizzard_ProfessionsRecipeList.lua:356,379). Note: the analyzer's forever flavor lacks `SetCraftableCount`, so the call site carries a cited `---@diagnostic` note instead; removing the note reds CI, fixing nothing |
| `ProfessionsRecipeListMixin.Event.RefreshCraftableCount` | used, Lua: the same list repaints visible counts through it (Interface/AddOns/Blizzard_ProfessionsTemplates/Blizzard_ProfessionsRecipeList.lua:91) |
| `ADDON_LOADED` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/AddOnsDocumentation.lua (AddOnLoaded event, LiteralName ADDON_LOADED) |
| `hooksecurefunc` | unknown: no doc row and no Blizzard call site in this mirror snapshot. Called only presence-gated inside pcall (drawer macro editor, crafting recipe list), degrading to no hooks where the client lacks it |

Names the conceal module adds, verified against the Forever branch at
1.60.1 (71346), in the same pass as the code that reads them. Every
row is read presence-gated; the frame globals are resolved by name
through `_G` and never read bare, so they carry no allowlist entry
and an absent frame is skipped, never an error.

| Name | forever |
| --- | --- |
| `UnitExists` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua (UnitExists; the conceal scan names `target` through it) |
| `PLAYER_REGEN_DISABLED`, `PLAYER_REGEN_ENABLED`, `PLAYER_TARGET_CHANGED`, `UNIT_TARGET`, `PLAYER_ENTERING_WORLD` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua (the regen and target events; UNIT_TARGET filtered to `player`) |
| `UNIT_SPELLCAST_START`, `UNIT_SPELLCAST_CHANNEL_START` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/UnitDocumentation.lua (both filtered to `player`, so a cast starting re-hides the cast bar Conceal turned off; events are strings, so no allowlist entry) |
| `SPELL_FLYOUT_UPDATE` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/SpellBookDocumentation.lua (re-checks `SpellFlyout:IsShown()` at evaluation time; no flyout open event exists) |
| `PlayerFrame`, `PetFrame`, `TargetFrame` | used, Lua: Interface/AddOns/Blizzard_UnitFrame/Mainline/PlayerFrame.xml, Mainline/PetFrame.xml, Mainline/TargetFrame.xml (PetFrame parents to PlayerFrame, so fading both compounds) |
| `BuffFrame`, `DebuffFrame` | used, Lua: Interface/AddOns/Blizzard_BuffFrame/BuffFrame.xml (no BuffList or DebuffList global exists in Forever) |
| `SwingTimerMainHandFrame`, `SwingTimerOffhandFrame`, `SwingTimerRangedFrame` | used, Lua: Interface/AddOns/Blizzard_SwingTimer/Blizzard_SwingTimer.xml (offhand and ranged are weapon-dependent, so presence-gated per element) |
| `PlayerCastingBarFrame` | used, Lua: Interface/AddOns/Blizzard_UIPanels_Game/Mainline/CastingBarFrame.xml (its checkbox hides it outright, ignoring the fade rules) |
| `EssentialCooldownViewer`, `UtilityCooldownViewer`, `BuffIconCooldownViewer` | used, Lua: Interface/AddOns/Blizzard_CooldownViewer/CooldownViewer.xml |
| `MainActionBar`, `MultiBarRight`, `MultiBarLeft`, `MultiBarBottomRight`, `MultiBarBottomLeft`, `MultiBar5`, `MultiBar6`, `MultiBar7` | used, Lua: Interface/AddOns/Blizzard_ActionBar/Mainline/MainActionBar.xml and Shared/MultiActionBars.xml (Forever has no ActionBar1-8 or MainMenuBar globals; bars 2-5 map in the `MultiBar1-4_IsVisible()` order in Shared/MultiActionBars.lua, which is Edit Mode's numbering) |
| `PetActionBar`, `StanceBar` | used, Lua: Interface/AddOns/Blizzard_ActionBar/Mainline/PetActionBar.xml, Mainline/StanceBar.xml (no PetActionBarFrame global exists in Forever) |
| `SpellFlyout` | used, Lua: Interface/AddOns/Blizzard_ActionBar/Shared/SpellFlyout.xml (hidden frame; Blizzard polls `SpellFlyout:IsShown()`) |
| `MicroMenu`, `BagsBar` | used, Lua: Interface/AddOns/Blizzard_MicroMenu/Camelot/MainMenuBarMicroMenu.xml, Interface/AddOns/Blizzard_MainMenuBarBagButtons/Camelot/MainMenuBarBagButtons.xml |
| `MinimapCluster` | used, Lua: Interface/AddOns/Blizzard_Minimap/Mainline/Minimap.xml (at 0% faded opacity Conceal fades it to 0, then hides it instead of trusting alpha; the polled hover reads frame `IsMouseOver()`, a frame method with no allowlist entry) |
| `ObjectiveTrackerFrame`, `QuickJoinToastButton` | used, Lua: Interface/AddOns/Blizzard_ObjectiveTracker/Blizzard_ObjectiveTracker.xml; QuickJoinToastButton is called in Interface/AddOns/Blizzard_ActionBar/Mainline/ActionButtonUtilOverrides.lua (no FriendsMicroButton or QuestWatchFrame global exists in Forever) |
| `StatusTrackingBarManager.MainStatusTrackingBarContainer` | used, Lua: Interface/AddOns/Blizzard_StatusTrackingBar/Mainline/StatusTrackingBar.xml (the container the xp module already rows through the manager) |

Names the spelunker module adds, verified against the Forever branch at
1.60.1 (71346), in the same pass as the code that reads them. Every
row is read presence-gated; rows without a doc entry carry a shape
test instead of a signature. The achievement id and criteria strings
are client database data: 62033 is what the Legacy Challenges window
links, confirmed only in the live client, never from the mirror.

| Name | forever |
| --- | --- |
| `GetAchievementNumCriteria` | bare (C-side global; called bare by Forever Legacy code: Interface/AddOns/Blizzard_LegacySystem/Blizzard_LegacyChallengeButton.lua:162) |
| `GetAchievementCriteriaInfo` | bare (C-side global; called bare by Forever Legacy code: Interface/AddOns/Blizzard_LegacySystem/Blizzard_LegacyChallengeButton.lua:172 — returns criteriaString, criteriaType, criteriaCompleted, quantity, reqQuantity, charName, criteriaFlags) |
| `CRITERIA_UPDATE` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/AchievementInfoDocumentation.lua (no payload); Forever Legacy window registers it (Interface/AddOns/Blizzard_LegacySystem/Blizzard_LegacyChallenges.lua:5) |
| `ACHIEVEMENT_EARNED` | ok, documented: Interface/AddOns/Blizzard_APIDocumentationGenerated/AchievementInfoDocumentation.lua (payload achievementID, alreadyEarned); Forever Legacy window registers it (Interface/AddOns/Blizzard_LegacySystem/Blizzard_LegacyChallenges.lua:4) |
| `LFGDungeonListButton_SetDungeon` | used, Lua: Interface/AddOns/Blizzard_GroupFinder/Shared/LFGFrame.lua:1483 (the setter both LFD lists paint through; not protected, and the hook never calls the queue or selection path) |
| `GetLFGDungeonInfo` | used, Lua: called bare by the same setter (Interface/AddOns/Blizzard_GroupFinder/Shared/LFGFrame.lua:1484); first return is the dungeon display name |
| `LFDQueueFrame_Update` | used, Lua: Interface/AddOns/Blizzard_GroupFinder/Mainline/LFDFrame.lua:690 (rebuilds the list and repaints visible rows; read through `_G`, presence-gated) |
| `worldquest-tracker-checkmark` (atlas) | used, XML: the Legacy Challenges check itself (Interface/AddOns/Blizzard_LegacySystem/Blizzard_LegacySystemTemplates.xml:123,264) |
| `LFGListingActivityView_InitActivityButton` | used, Lua: Interface/AddOns/Blizzard_GroupFinder_VanillaStyle/Blizzard_LFGVanilla_Listing.lua:1108 (paints each listing activity row; elementData carries the activity shortName the row shows) |
| `LFGListingActivityView_InitActivityGroupButton` | used, Lua: Interface/AddOns/Blizzard_GroupFinder_VanillaStyle/Blizzard_LFGVanilla_Listing.lua:1064 (paints group headers off the same pooled template; hooked hide-only so a recycled mark never lands on a header) |
| `LFGListingActivityView_UpdateActivities` | used, Lua: Interface/AddOns/Blizzard_GroupFinder_VanillaStyle/Blizzard_LFGVanilla_Listing.lua:964 (rebuilds the activity tree and repaints visible rows; read through `_G` with `LFGListingFrame.ActivityView`, presence-gated) |
