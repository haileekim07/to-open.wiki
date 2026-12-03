C:\Users\Administrator\Downloads\My-Portfolio-main>npm install --legacy-peer-deps
npm warn deprecated node-domexception@1.0.0: Use your platform's native DOMException instead

added 182 packages, and audited 189 packages in 2m

38 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
npm warn install-scripts 4 packages have install scripts not yet covered by allowScripts:
npm warn install-scripts   @google/genai@2.32.0 (preinstall: echo 'preinstall: no-op')
npm warn install-scripts   esbuild@0.25.12 (postinstall: node install.js)
npm warn install-scripts   protobufjs@7.6.6 (postinstall: node scripts/postinstall)
npm warn install-scripts   esbuild@0.28.2 (postinstall: node install.js)
npm warn install-scripts
npm warn install-scripts Run `npm install-scripts ls` to review, or `npm install-scripts approve <pkg>` to allow.

C:\Users\Administrator\Downloads\My-Portfolio-main>npm run build

> react-example@0.0.0 build
> vite build

(!) Your Vite config uses features that are unsupported by `configLoader: 'native'`, which is planned to become the default in a future major version of Vite:
  - `__dirname` (vite.config.ts:21:40). Use `import.meta.dirname` instead
Set `VITE_CONFIG_NATIVE_IGNORE_WARNING=true` to suppress this warning.
vite v8.4.1 building client environment for production...
✓ 6 modules transformed.
computing gzip size...
dist/index.html                  1.63 kB │ gzip:  0.74 kB
dist/assets/index-VIRhYvIr.css  24.72 kB │ gzip:  5.48 kB
dist/assets/index-CREhZ3C6.js   49.90 kB │ gzip: 11.67 kB

✓ built in 519ms

C:\Users\Administrator\Downloads\My-Portfolio-main>