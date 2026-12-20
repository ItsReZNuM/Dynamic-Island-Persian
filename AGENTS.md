# AGENTS.md — Dynamic Island Persian

Persistent engineering memory, architecture notes, and release/version-control rules for **Dynamic Island Persian** (`dynamic-island-persian`).

---

## 1. Project Identity & Repositories

- **Mod ID:** `dynamic-island-persian`
- **Author:** `ItsReZNuM` (`https://reznum.ir`, `https://github.com/ItsReZNuM`)
- **Upstream Base:** Forked from [`devcode90/Dynamic-Island-for-Windows`](https://github.com/devcode90/Dynamic-Island-for-Windows) (`v1.4.0`), kept independent under Windhawk Overlap **Option 1** (regional Iranian financial feeds + Persian/Jalali-first localization) with non-regional features also offered upstream via [devcode90/Dynamic-Island-for-Windows#222](https://github.com/devcode90/Dynamic-Island-for-Windows/issues/222).
- **Primary Repo (Source of Truth):** `ItsReZNuM/Dynamic-Island-Persian` (`main`)
  - `dynamic-island-persian.wh.cpp` — single-file Windhawk tool mod (`@include windhawk.exe`, C++23, Direct2D/DirectWrite/DWM/WinHTTP/WinRT).
  - `README.md` — bilingual Persian + English documentation and showcase previews (`previews/showcase.gif` width `460`, etc.).
  - `CHANGELOG.md` — SemVer changelog (`1.0.0`, `1.1.0`, `1.2.0`, plus historical upstream `1.4.0` section).
  - `previews/` — static screenshots, `blur.mp4`/`blur.gif`, and `showcase.gif` (`420x228`, 25 fps, 32 colors, `14.43 MB` seamless pan).
- **Windhawk Submission Fork:** `ItsReZNuM/windhawk-mods` (`main`, tracks `mods/dynamic-island-persian.wh.cpp`)
  - Submitted to [`ramensoftware/windhawk-mods#8320`](https://github.com/ramensoftware/windhawk-mods/pull/8320).
  - Listed in Windhawk `2.0 beta 1+` under **"Show external mods"** (unreviewed catalog).
  - **Important:** Only sync `mods/dynamic-island-persian.wh.cpp` to `ItsReZNuM/windhawk-mods` when ready to update PR `#8320`. Every push to `windhawk-mods` requires commenting `/ai-review` (max **3 AI reviews per 24 hours**) and then `/ready-for-reviewer` on PR `#8320` for users to receive the new commit in Windhawk's external catalog.

---

## 2. Core Architecture & Custom Persian Features

### Defaults & UI Shape
- **Default Shape:** `Appearance.ShapeStyle: notch` (`Settings::notchStyle = true` — macOS Notch, top-edge flush; auto-disabled when anchored at bottom). Users can switch between `notch`, `default` (Apple Pill), and `w11` in Settings or right-click menu.
- **Glass Theme (`ThemePreset::Glass`, index `8`, `#323232` / `#E2E6EE` / `#FFFFFF38`):** Appended before `Custom` (`9`). Auto-enables `BackdropMaterial::Blur` (`kAccentEnableBlurBehind`) when `BackdropMaterial` is `none`, skips `FillSurfaceDepth` and `FillAccentBloom` (`isNeutralGlass`), and pairs neutral `#323232` with subtle `FillGlassSheen` (`7% -> 1.5% -> 0%`) so desktop colors show cleanly without blue/cyan tint. Right-click `Transparency` / `Themes.PillOpacity` scales `backdropFillAlpha` (`0.92 * pow(t, 2.7)`, default `0.08f`) and `backdropTint` (`0.05..0.70`, default `0.145f`) while keeping `renderSettings.pillOpacity = 1.0f` when DWM Blur is active so foreground text/icons never dim.
- **Default Language:** `Modules.Language: en` (`en` default for global catalog compliance; supports `fa` and `auto` via `GetUserDefaultUILanguage()`). Right-click context menu includes **`Language / زبان`** submenu (`kLangMenuIdBase = 70`, persisted per-install via `LanguageOverride` until Settings `Modules.Language` changes).
- **Default Weather City:** `Tehran` (blank falls back to `wttr.in` IP geolocation).

### Bilingual Localization (`EN` / `FA`)
- `g_uiLanguage` (`UiLanguage::English` or `UiLanguage::Persian`), `IsPersianUi()`, `Loc()`, `LocDigits()`, `LocThousands()` (uses `U+066C` Persian thousands separator `٬` and `U+06F0..U+06F9` digits).
- `FormatIslandTime()` uses `ToPersianDigits()` + `WidestDigitForm()` when Persian UI is active.
- `FormatIslandDate()` uses `GetJalaliMonthName()` when Jalali is enabled or `GetPersianGregorianMonthName()` when Jalali is off and Persian UI is active.
- **Calendar Dashboard (`DrawCalendarDashboard`):**
  - Supports Jalali (`GregorianToJalali`, `GetJalaliDaysInMonth`, leap-year accurate) and Gregorian.
  - **2-letter weekday headers** rendered with `calHeaderFormat_` (`11.2f * ts`, centered) so Saturday/Sunday and Tuesday/Thursday stay distinct:
    - English: `Su`, `Mo`, `Tu`, `We`, `Th`, `Fr`, `Sa`
    - Persian: `یک` (`\x06CC\x06A9`), `دو`, `سه`, `چه`, `پن`, `جم`, `شن`
  - **RTL Grid Mirroring:** In Persian UI (`curLang == UiLanguage::Persian`), weekday columns mirror right-to-left (`visCol = 6 - col`).
  - **Friday-only Weekend & Official Holidays (`JalaliHolidays`):** `fridayOnlyWeekend` applies only when Jalali or Persian UI is active; Gregorian English keeps Saturday+Sunday weekends. In Jalali mode, both Fridays and official Iranian holidays from `https://www.time.ir/` (`day_list` JSON + `mainDate__holiday` HTML fallback) are highlighted in red; holidays are fetched lazily only when the Calendar tab opens and cached on disk in `jalali_holidays.txt` (one 4-byte bitmask per Jalali month, joined on shutdown via `JalaliHolidays::Shutdown()`).
- **Lightweight System Flyouts (`KeyboardLayoutMonitor`, `NetworkMonitor`):**
  - `Modules.KeyboardLayout` (`DrawKeyboardLayout`): polls active foreground `HKL` (including UWP `ApplicationFrameWindow` child threads, ignoring `Win+Space` switcher overlays) every `80 ms` with zero extra hooks, firing a `1.6 s` `FA`/`EN` flyout only when language changes on the same window (no `Alt+Tab` spam).
  - `Modules.NetworkIndicator` (`DrawNetworkStatus`): dynamically loads `iphlpapi.dll` (`NotifyRouteChange2` + `GetBestInterface` + `GetIfEntry`, `550 ms` debounce, `CancelMibChangeNotify2` in `StopThreads`) for zero-thread, zero-polling, low-RAM Connected/Disconnected flyouts (`Wi-Fi` / `Ethernet` / `Internet`).
  - `DoNotDisturbIndicator` popup alert was removed cleanly; silent `NotificationRespectDnD` (`g_isDnDActive`) remains active.

### Focus Timer (`TimerTabLayout`)
- Rotary drag/scroll dial + customizable presets (`TimerFocusPresets`, `TimerBreakPresets`).
- `NormalizeNumericInput()` converts Persian (`U+06F0..U+06F9`), Arabic-Indic (`U+0660..U+0669`), `،` (`U+060C`), and `؛` (`U+061B`) before `_wtoi`.
- Alarm playback uses `GetWindowsDirectoryW` + lock-safe `GetSettingsCopy()` outside `g_settingsMutex`.

### Market & Crypto Feeds (No Telegram / VPN-Free)
- **Strict Policy:** Zero `t.me` / Telegram scraping (`MarketTelegramChannel` removed). Do **not** mention VPNs or internet filtering in Market/Crypto UI strings, PR descriptions, or `README.md`.
- **Market Thread (`MarketThreadProc`, wakes on `g_marketRefreshEvent`):**
  - Live Dollar (USDT -> Toman): **`apiv2.nobitex.ir`** (`/market/stats?srcCurrency=usdt&dstCurrency=rls`) primary → **`api.wallex.ir`** (`/v1/markets`, `USDTTMN`) fallback → **`call.tgju.org`** fallback.
  - Gold & Coins (18k Gold, Bahar, Half, Quarter, 100-soot derived from `geram18`): `call.tgju.org/ajax.json` + `api.tgju.org/v1/market/indicator/...`.
  - Card toggles (`needGold18Card` vs `needSoot`): `18k Gold` and `100-soot` cards are pushed independently; `geram18` is still fetched if either is enabled.
- **Crypto Thread (`CryptoThreadProc`, wakes on `g_cryptoRefreshEvent`):**
  - Default `BTC,GRAM,TRX,ETH,SOL,BNB` (up to 6).
  - Fallback chain: **Nobitex** (`/market/stats?dstCurrency=usdt` + `/market/udf/history`) → **Wallex** (`api.wallex.ir/v1/markets`) → **TGJU** → **CoinGecko** → **MEXC** → **Gate.io**.
  - **Wallex Parser (`ParseWallexMarketStats`):** Must strictly brace-match (`{ ... }` ignoring braces inside JSON strings) inside the target symbol's own JSON object — never use a fixed byte slice.

### To-Do List (`TodoTabLayout` / `DrawTodoDashboard`)
- Default `TodoRtl: false` and `UseTodoRtl(s) = s.todoRtl || IsPersianUi()` → **LTR (`چپ‌چین`) in English**, automatically switches to **RTL (`راست‌چین`) in Persian**.
- Default font `Vazirmatn` (`ResolveInstalledPersianFamily` probes `preferred → Vazirmatn → Vazir → Vazirmatn RD → Sahel → Shabnam → Tahoma` via `IDWriteFontCollection` because `CreateTextFormat` silently succeeds for missing fonts).
- `HandleTodoKeyDown` swaps `VK_LEFT`/`VK_RIGHT` in RTL drafts; deleting/clearing tasks keeps `g_todoUi.editIndex` synced or calls `EndTodoInputSession` outside `g_stateMutex`.

---

## 3. Critical Windhawk & Stability Constraints

1. **No Invisible / Literal Unicode Formatting Chars in `.wh.cpp`:**
   - Windhawk's `Manual review` CI rejects literal `U+200C` (ZWNJ) or directional marks in source code. Always use C++ hex escapes (`\x200C`, `\x06CC`, etc.) inside `L"..."` string literals.
2. **Thread Lifecycle & WinHTTP Shutdown Safety:**
   - `StopThreads()` waits `3000 ms` per thread before DLL unload.
   - All `WinHttpOpenRequest` handles (`HttpGetEx` and `HttpPostJson`) register via `RegisterInflightRequest` under `g_httpInflightMutex` and are force-closed by `AbortInflightRequests()` in `StopThreads()` so workers unblock immediately.
   - `g_songIdThread` uses `[[clang::no_destroy]] std::optional<std::thread>` and is joined + `.reset()` in `StopThreads()`.
   - Never share one `g_settingsChangedEvent` across worker threads; use dedicated auto-reset wake events (`g_weatherWakeEvent`, `g_marketRefreshEvent`, `g_cryptoRefreshEvent`, `g_mediaRefreshEvent`).
3. **Direct2D Resources & Mutex Hygiene:**
   - Reuse cached `AcquireBrush()` / `RoundStroke()` rather than allocating brushes/strokes inside hot draw loops.
   - Reset every custom `IDWriteTextFormat` (including `calHeaderFormat_`, `calGridFormat_`, `vazir*Format_`) in both `DiscardDeviceResources` and `EnsureFormats`.
4. **Network Disclosure Consistency:**
   - The `Network access` tables in both `README.md` and `dynamic-island-persian.wh.cpp` (`==WindhawkModReadme==`) must always stay 100% synchronized with actual endpoints, triggers, and off-toggles (e.g., Nobitex/Wallex/TGJU note turning off *both* Market and Crypto tabs).

---

## 4. Verification Commands

### Compile Check (Windhawk Bundled Clang)
Must pass with 0 errors after any edit to `dynamic-island-persian.wh.cpp`:
```powershell
$clang = "C:\Program Files\Windhawk\Compiler\bin\clang++.exe"
$whApi = "C:\Program Files\Windhawk\Compiler\include\windhawk_api.h"
# Include a small wrapper header defining WH_MOD_ID, WH_MOD_VERSION, and #include $whApi:
& $clang -std=c++23 -O2 -DUNICODE -D_UNICODE -DWH_MOD -x c++ -include wh_defs.hpp -c dynamic-island-persian.wh.cpp -o mod_check.o
```

### Invisible Character Scan (Windhawk Manual Review Guard)
Check before committing `.wh.cpp`:
```powershell
python -c "s=open('dynamic-island-persian.wh.cpp',encoding='utf-8').read(); print([hex(ord(c)) for c in s if ord(c) in (0x200B,0x200C,0x200D,0x200E,0x200F,0xFEFF)])"
```
Expected: `[]`.

---

## 5. Versioning & Git Workflow

- **Semantic Versioning (`MAJOR.MINOR.PATCH`):**
  - Update `// @version` at line 5 of `dynamic-island-persian.wh.cpp`.
  - Document all user-facing fixes and features under `## [X.Y.Z] — YYYY-MM-DD` in `CHANGELOG.md`.
  - Tag every release cleanly on `ItsReZNuM/Dynamic-Island-Persian`: `git tag -a vX.Y.Z -m "Release vX.Y.Z: ..."` and `git push origin main --tags`.
- **Commit Style (Conventional Commits):**
  - `feat(scope): ...` for new features or behavior changes
  - `fix(scope): ...` for bug fixes
  - `docs(scope): ...` for `README.md`, `AGENTS.md`, or previews
  - `chore(release): ...` for version bumps and `CHANGELOG.md` release cuts
- **Windhawk Catalog Sync (`ItsReZNuM/windhawk-mods`):**
  - Keep `## Changelog` (`* Initial release` while PR `#8320` is still a new-mod PR; once merged, use release bullet points per Windhawk template) and `## Mod authorship` intact in PR `#8320`.
