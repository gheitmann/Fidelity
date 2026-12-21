# Fidelity 1.4 for MediaPortal 1.39

Unofficial port of the **Fidelity** skin (1.4.0.0 by Harley) to MediaPortal
1.39, x86 and x64. Fidelity is a classic 1280x720 skin with curved dark-blue
glass art, five-icon Basic Home, analog clock, weather media, logos and plugin
window skins.

## Status

| Item | Value |
|---|---|
| Package | `Fidelity-1.4.1.2-MP139.mpe1`, 15,322,233 bytes, 1,062 files |
| Skin folder | `Fidelity 1.4` (original name kept) |
| Extension GUID | `b6500acd-94a0-477f-b36c-f1c37a888824` |
| SHA-256 | `31ed15b73ca3b21710c9e252160c10d8713e6a0f3cd73e1e6c97c4ede3b996cd` |
| Static audit | 210 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts; 48 unresolved texture names are plugin/logo assets |
| Client test | x64 and x86: `Main: Skin is Fidelity 1.4 using theme Skin default`; real skin loaded (`Skin Folder ...\data\skin\Fidelity 1.4`); Basic Home renders five-icon menu (Pictures, Music, TV selected, Settings, Videos), analog + digital clock, date and TV caption; no missing textures |

## Port changes

- Skin `references.xml` version raised from 1.2.0.0 to 1.4.0.0 so MediaPortal
  1.39 accepts Fidelity instead of falling back to Titan.
- Updated 1.39 window IDs: global search music 510 -> 30886, settings general
  705 -> 1016, topbar home 3004 -> 3005.
- Mapped undefined `dingbats` font in `mytvFullScreen.xml` to `font12`.
- Added `Media/empty.png` fallback; installed `SF Old Republic.ttf` to `%Fonts%`.
- Outdated bundled 2011 plugins (`GUIGlobalSearch.dll`, `InfoService.dll`) are
  omitted; 1.39 ports or existing installations are used. All original skin
  media and XML files are kept.

- Legacy `<type>togglebutton</type>` controls mapped to `<type>button</type>`
  (unknown control in 1.39; caused NullReferenceException errors).

- 1.4.1.2: legacy `progress1` mapped to `progress` and empty font aliases mapped to `font12`; duplicate image control IDs in `common.backgroundcolour.xml`/`common.window.lastfm.xml` set to 0 (removes `MyMusicPlayingNow.xml` GUIImage→GUILabelControl log errors).

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Fidelity-1.4.1.2-MP139.mpe1`, then select **Fidelity 1.4** in the skin settings.

Origin and licence: see `NOTICE.md`.
