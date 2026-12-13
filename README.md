# Boteco Pro — Website

Public website of the [Boteco Pro ecosystem](https://github.com/marcelo-m7/boteco-pro). The operational backend targets Odoo Community 20.0 and remote fiscal integration targets Odoo Online Enterprise 20.x. This website is independent of Odoo; it neither installs Odoo nor calls the fiscal instance directly. Never bundle Odoo API keys in browser code. Any future integration requires a versioned server-side contract and explicit security review.

Use the existing pnpm toolchain and package.json scripts. No website runtime changes are part of the Odoo version alignment.
