# chat-widget

Part of the SSTrader workspace - see the root `../CLAUDE.md` for the workspace layout and cross-cutting conventions.

**Overview:** **Public** (ISC, `ganev11/chat-widget`) embeddable chat widget for sportsbooks — the reference client of the chat service. Its renderers are also the app's chat UI.

## Commands

- `npm run dev` — demo sportsbook page on port 5174 (`?key=<api key>&api=http://localhost:3005/v1`;
  `demo/inline.html` = inline mode). The chat service must allow the origin (`CHAT_CORS_ORIGINS`)
- `npm run build` — `dist/sst-chat.js` (IIFE, `<script>`, `window.SSTChat`) and `dist/sst-chat.mjs`
- Preact + Tailwind v4, rendered in a shadow root (CSS compiled into the bundle, rem pinned to px,
  `@property` rules hoisted to the page). Config at `init()`: public `apiKey`, `mode` floating|inline,
  `language` (es/en/bg built in, `src/i18n/`), `oddsFormat` (decimal|fractional — renderers take
  `price()` from the i18n context), `jurisdiction`, `customerStatus`, `theme` (presets light/dark → `--cw-*` CSS variables,
  `src/theme.js`), `onAction` (betslip: `add_to_betslip`, `add_bet_builder`, `open_event`), `onEvent`.
  Browser keeps only an anonymous visitor id and the chat_id per user; the conversation is
  reloaded with `GET /chat/chats/:chat_id`. It is public: no internal URLs/keys in it, no real
  sportsbook names
- Every `.jsx` starts with `/** @jsxImportSource preact */` (consumers' bundlers, e.g. Vite's dep
  scan, otherwise assume React). SVG attributes must be kebab-case (`stroke-width`): Preact passes
  them through verbatim
