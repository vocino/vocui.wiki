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
currency") before code work continues. Re-verified 2026-11-04 at (70790): the inter-build diff touches only BattleNet whisper handling, unread by this package, and every row below still resolves there. Re-verified 2026-11-07 at (70840): the inter-build diff touches only BattleNet whisper handling, the chat edit box, social toasts, glue character select, and subscription UI, unread by this package, and every row below still resolves there. Re-verified 2026-11-07 at (70862): the inter-build diff touches only Barbershop UI, gamepad utilities, and version.txt, unread by this package, and every row below still resolves there. Re-verified 2026-12-08 at (71309): the inter-build diff touches only generated API docs, tutorials, professions templates, unit frames, transmog, mail, LFG, glue, collections, barbershop, world map, quest navigation, and settings; the one ledger-cited file (TradeSkillUIDocumentation.lua) gains only an additive function, and every row below still resolves there.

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
| `GetSpellBaseCooldown` | unknown: no doc row and no Lua call site in this mirror snapshot. The go-back timer reads it presence-gated inside pcall and keeps a plain reset=combat without it |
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
