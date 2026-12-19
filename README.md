# bolt.diy builds

GitHub Actions builds and deploys the bolt.diy web app to Cloudflare Workers,
then builds a debug Android APK that opens the deployed web app.

## Required repository secrets

Add these in **Settings → Secrets and variables → Actions**:

- `CLOUDFLARE_API_TOKEN`: a Cloudflare API token permitted to deploy Workers.
- `CLOUDFLARE_ACCOUNT_ID`: the Cloudflare account ID.

The Cloudflare account must have `workers.dev` enabled. Push to `main` or run
the **Build and deploy bolt.diy** workflow manually. Each successful run
publishes the web build and Android APK as workflow artifacts.

The APK is debug-signed for testing and is not ready for Play Store release.
