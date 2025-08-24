# GuideBot

Minimal TypeScript NPC engine + behaviors. Build outputs to dist/.

Build
- Install Node.js 18+
- npm install
- npm run build

Using in your world engine
- Import dist/ files or copy src/ as a script and bind platform hooks in engine.ts.
- Configure intents in config/dialogue.en.json.

Structure
- src/engine.ts — dialogue and interaction engine
- src/behaviors.ts — optional behavior modules
- config/dialogue.en.json — content
- dist/ — compiled JS
