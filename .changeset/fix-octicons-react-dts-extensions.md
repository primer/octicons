---
'@primer/octicons-react': patch
---

Include explicit `.js` file extensions in generated `@primer/octicons-react` declaration imports and re-exports under `dist/icons/*.d.ts` so `moduleResolution: "node16"` / `"nodenext"` resolves icon and `IconProps` types cleanly instead of falling back to `any`.
