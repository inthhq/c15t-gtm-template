# Inth CMP for Google Tag Manager

The Google Tag Manager Community Template Gallery template for
[Inth](https://inth.com), the consent management platform (CMP).

The tag loads the Inth consent banner and sends the visitor's choices to
Google Consent Mode v2. Inth is registered with IAB Europe as a Transparency
and Consent Framework (TCF) CMP, with CMP ID 490. Load `inth.iab.js` to use
the IAB TCF banner.

Full guide: [Google Tag Manager in the Inth docs](https://inth.com/docs/sdk/integrations/google-tag-manager#use-the-gtm-template-instead).

## When to use this template

Use the template on sites that you manage only through GTM. When you control
the site code, use the `googleTagManager` helper of the Inth SDK instead. Do
not use both on the same page.

## Set up the tag

1. In GTM, open **Templates**, search the Community Template Gallery for
   **Inth CMP**, and add it. Until the gallery lists it,
   download [`template.tpl`](template.tpl) and import it under
   **Tag Templates > New > ⋮ > Import**.
2. Create a tag from the template. Set its trigger to
   **Consent Initialization - All Pages**.
3. Set **Inth script URL** to your Inth project's script, such as
   `https://your-project.inth.app/inth.js`. To load the SDK from jsDelivr
   instead, use an exact version, such as
   `https://cdn.jsdelivr.net/npm/@inth/sdk@1.0.1/lib/browser/dist/inth.js`,
   and set **Project URL** to your Inth project URL. Tags such as `latest`
   and version ranges are not accepted.
4. Under **Consent categories**, tick each purpose that your container's tags
   serve.
5. Under **Default consent state**, set what Google's tags can do before the
   visitor makes a choice. If you add rows for specific regions, also add a
   row with **Region** blank for all other regions.
6. If your page already loads the Inth script tag, untick
   **Load Inth from this tag**. The tag then only sends consent to Google's
   tags.

When Inth knows the visitor's choices, the tag sends a Consent Mode `update`
and pushes a `consent-update` event to the data layer. Give each tag that is
not a Google tag a consent check and a `consent-update` Custom Event trigger.

## Script URLs

| Source | Files |
| --- | --- |
| Your Inth project (`https://<project>.inth.app/`) | `inth.js`, `inth.headless.js`, `inth.iab.js` |
| jsDelivr (`https://cdn.jsdelivr.net/npm/@inth/sdk@<version>/lib/browser/dist/`) | `inth.js`, `inth.headless.js`, `inth.iab.js` |

The template code refuses all other URLs: other files, other paths, and
jsDelivr tags or version ranges. Its `inject_script` permission is broader. It
allows any URL that starts with `https://*.inth.app/inth` or
`https://cdn.jsdelivr.net/npm/@inth/sdk@`.

## Test

The `___TESTS___` section of `template.tpl` holds the template's test
scenarios. To run them, import `template.tpl` into the GTM template editor,
open the **Tests** tab, and click **Run Tests**.

The template's source is in the Inth SDK repository, at
[`packages/sdk/browser/gtm-template`](https://github.com/inthhq/inth/tree/main/packages/sdk/browser/gtm-template).
Its test suite also runs the template against the real Inth SDK.

## Release a new version

1. Copy `template.tpl` from the SDK repository into this repository, and
   commit it.
2. Add that commit's SHA to the top of `versions` in `metadata.yaml`, with
   short `changeNotes`. Do not edit earlier entries.
3. Commit `metadata.yaml`, and merge with a merge commit. A squash or rebase
   merge changes the SHA, so the gallery cannot find the version.

## License

[Apache License 2.0](LICENSE). Copyright 2026 Inth.
