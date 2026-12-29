# Chinese locale resources for Celestial

These translations target the English UI in Celestial 2.4.4 for macOS. The launcher source and its language selector live outside this release repository. The files here are for maintainer integration.

| Locale | Display name | Example action |
| --- | --- | --- |
| `zh-CN` | 简体中文 | 导入皮肤 |
| `zh-TW` | 繁體中文 | 匯入造型 |

## Integration

1. Compare each locale with the current English resources in the launcher. Each `index.ts` exports the same 11 namespaces, with 1,733 strings per locale. Keep the existing fallback for any new keys.
2. Place the two directories alongside the other locales. Register both codes and display names in the built-in language list used by setup and Settings. Preserve the current default and saved preferences.
3. Review the files under `supplemental/` separately. Their 335 entries per language cover additional UI text such as the Mac **Apply skins** button, import prompts and theme names. The keys and placeholder names are proposals. Map them to the corresponding components before use. The locale entry points deliberately exclude these files.

## Review before release

- Check the platform-specific help and diagnostics on Windows. The Chinese security prompts ask users to verify the download source and signature and keep system protection enabled. The language FAQ assumes both options are available.
- Confirm the intended meaning of **Heart URL** in the Creator Hub import defaults. The translations retain the English label in parentheses.
- Switch between English and both Chinese options, restart the launcher and check that the selection persists. Check count-based messages, long tooltips, narrow layouts and the Mac library toolbar. Keep the literal confirmation text `delete` unchanged.
