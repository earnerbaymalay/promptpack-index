# PromptPack Index

Public catalog registry for [Palexus PromptPack Marketplace](https://github.com/earnerbaymalay/promptpack-marketplace), served via GitHub Pages at:

`https://earnerbaymalay.github.io/promptpack-index/index.json`

## Security & Hosting Model

- **Free starter packs (`price_usd: 0`):** Hosted publicly under `packs/*.promptpack` with full Ed25519 signatures verified against `index.json`.
- **Paid packs (`price_usd > 0`):** Catalog metadata and Ed25519 signatures are listed in `index.json` with `"download_url": ""`. Paid `.promptpack` archives are stored in a private Cloudflare R2 bucket and delivered via 15-minute pre-signed URLs minted by the Stripe Fulfillment Worker after verified payment.

## Schema Validation

Every pull request is validated automatically by `.github/workflows/validate-index.yml`:
1. Valid JSON syntax in `index.json`.
2. Real 128-character hex Ed25519 signatures (no `"ed25519"` placeholders).
3. Paid packs (`price_usd > 0`) must have an empty `download_url` and must not commit binaries under `packs/`.
4. Free packs (`price_usd == 0`) must exist in `packs/` and match their `index.json` `id` and Ed25519 signature.

## License

Licensed under the [Apache License 2.0](LICENSE). You may use, modify and redistribute this project, including commercially, provided you keep the copyright notice and the [NOTICE](NOTICE) file, credit the original project and author (earnerbaymalay), and state any changes you made. The name "PromptPack Index" and related branding are not licensed for use as the name of a derivative product.

If you build on PromptPack Index, please link to https://github.com/earnerbaymalay/promptpack-index in your README or credits screen.

