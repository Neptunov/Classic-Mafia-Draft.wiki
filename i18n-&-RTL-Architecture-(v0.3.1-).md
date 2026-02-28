# 🌍 i18n & RTL Architecture (v0.3.1+)

The Classic Mafia Draft App uses a dynamic Context Provider to manage languages.

## Dictionary Fallbacks
All dictionaries (`en.js`, `ru.js`, etc.) must strictly mirror the exact JSON structure of `en.js`. If a key is missing in a foreign dictionary, the application will not crash; it will naturally fallback to the English string.

## The Right-to-Left (RTL) Flip

When an RTL language (like Hebrew) is selected, the `LanguageContext` dynamically injects `document.documentElement.dir = 'rtl'` into the browser's root element. 

**Important for Future CSS:** Do not use `margin-left`, `margin-right`, `left`, `right`, or `text-align: left`. 
Instead, strictly use CSS Logical Properties:
- `margin-inline-start` (Becomes left in EN, right in HE)
- `margin-inline-end` (Becomes right in EN, left in HE)
- `insetInlineStart` (Replaces absolute `left`)
- `text-align: start` 
This guarantees the UI will perfectly mirror itself without requiring separate stylesheets.