# Fidelity 1.4 for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/fidelity-skin
- Original author(s): Harley
- Licence: No licence information was published in the original extension listing; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Fidelity** skin (1.4.0.0 by Harley) to MediaPortal
1.39, x86 and x64. Fidelity is a classic 1280x720 skin with curved dark-blue
glass art, five-icon Basic Home, analog clock, weather media, logos and plugin
window skins.

## Status

| Item | Value |
|---|---|
| Package | `Fidelity-1.4.1.3-MP139.mpe1`, 30,867,169 bytes, 1,663 files |
| Skin folder | `Fidelity 1.4` (original name kept) |
| Extension GUID | `b6500acd-94a0-477f-b36c-f1c37a888824` |
| SHA-256 | `3338cd2728ef118f6d96e5358ac4dd57bae285460d57d37e514bc88353dd420f` |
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

- 1.4.1.3: plugin layouts and media are now owned by the skin package. 601 missing files copied unchanged from the plugin packages (Trakt, VeraControl, MyPipes, Frustration, ClickfinderProgramGuide, MyFilms, MySports, ...), plus two invisible compatibility stub layouts in `movingpictures.xml` and `TVSeries.xml`; existing skin files kept. Validated in the x64/x86 portable clients: 56/56 plugin windows open, 0 skin errors.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Fidelity-1.4.1.3-MP139.mpe1`, then select **Fidelity 1.4** in the skin settings.

Origin and licence: see `NOTICE.md`.

## ShowTimes layout (1.4.1.4)

The skin now owns the ShowTimes layout: `tree/skin/Fidelity 1.4/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.4.1.4 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.4.1.5)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/Fidelity 1.4/MyFilms.xml` now has control 3 typed sortbutton (GUISortButtonControl), which MediaPortal logged as a type conversion error on window load, and invisible compatibility stubs for the bound ids the layout lacked (BtnGlobalOverlayFilter 7, BtnGlobalUpdates 8, loadingImage 22, dummyFacade controls 36-41, logos 2001, 2002, m_SearchAnimation 2080). The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.4.1.5 rebuilt with the replaced layout member(s) (tree/skin/Fidelity 1.4/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.4.1.6)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/Fidelity 1.4/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Fidelity 1.4: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.4.1.6 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## WebBrowser layout compatibility (1.4.1.7)

WebBrowser.xml now carries the invisible compatibility stub buttons the WebBrowser plugin (window 16002, shipped by the Avalon and Mustayaluca packages) binds via [SkinControl]: 2 btnBack, 3 btnForward, 4 btnRefresh, 5 btnStop, 6 btnHome, 8 btnUrl (type button, 1x1 at -10,-10, visible no); the placeholder layout only had a background image. no design changes; the complete WebBrowser layout other maintained skins carry uses the same six button controls.

Package 1.4.1.7 rebuilt with the replaced layout member (`WebBrowser.xml`); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: WebBrowser window 16002 opens on all 3 skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-webbrowser-x64.log, logs/sweep-webbrowser-x86.log).

## MyFilms detail layout compatibility (1.4.1.8)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.4.1.8 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.4.1.9)

Round-2 plugin layout fixes for MediaPortal 1.39: `hbar1.png`, `hiddenmenu_tab_up.png`, `myEmulators_logo.png`, `wikipedia_logo.png`, `SleepControl.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.4.1.9 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.4.3.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.4.3.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.4.3.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.4.3.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.4.3.2)

MediaPortal 1.39 skin fixes.

* Add complete WorldWeather.xml layout (window 7977) with the view panels bound to #WorldWeather.View / #WorldWeather.ConditionView.
* axiscameras.xml: replace the undefined TitanLight12 font with font12.
* Package 1.4.3.2 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
