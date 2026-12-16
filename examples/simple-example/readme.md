# Node example

Please read the documentation here: https://docs.passwordless.dev

1. Get your own API keys here: https://admin.passwordless.dev/signup
2. Create a `.env` file in the root of this project and add the following variables:
   - `PASSWORDLESS_SECRET=<YOUR_API_SECRET>`: Your API secret from the administration console.
   - (optional) - Uncomment `PASSWORDLESS_API_URL` if you are self-hosting Passwordless.
3. Replace the following:
   - `index.html > YOUR_BACKEND_URL`: This is where your own backend lives (this node.js example)
   - `index.html > API_KEY`: Your public API key obtained from the administration console.
   - (optional) `index.html > PASSWORDLESS_API_URL`: The URL of your Passwordless instance if self-hosting.
4. run `corepack enable` once to activate the pnpm version pinned in `package.json` (on Node.js 25 and newer, first install Corepack with `npm install -g corepack`).
5. run `pnpm install --frozen-lockfile` and `pnpm run build` in the repository root to build the passwordles-nodejs SDK.
6. run `pnpm install --frozen-lockfile` and start app with `pnpm run dev` in the sample app directory to spin up the sample to test with.

**Try online:** You can test this demo live at https://demo-backend.passwordless.dev/.

![Screenshot of the demo](https://user-images.githubusercontent.com/357283/238400654-8d2b67e3-4ec8-498a-bfc1-976918fd5414.png)
