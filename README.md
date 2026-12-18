# Doruva Consent: Google Tag Manager template

Free cookie consent for KVKK and GDPR with Google Consent Mode v2, as a Google Tag Manager tag template.

The template:

1. sets the Consent Mode v2 default before any other tag (`ad_storage`, `ad_user_data`, `ad_personalization`, `analytics_storage`, `functionality_storage`, `personalization_storage` denied; `security_storage` granted),
2. restores a returning visitor's choice from the `doruva_consent` cookie straight away,
3. loads the [Doruva Consent](https://github.com/doruva/doruva-consent) banner, which updates consent after every choice and pushes a `doruva_consent_update` event.

## Setup

1. In Tag Manager, add the template: *Templates → Tag Templates → Search Gallery → Doruva Consent* (or *New → ⋮ → Import* with `template.tpl` from this repository).
2. Create a tag with it, enter your cookie policy URL, and set the trigger to **Consent Initialization - All Pages**. The script and stylesheet load from the [npm package](https://www.npmjs.com/package/doruva-consent) on jsDelivr (latest 1.x) by default.
3. **Self-hosting (recommended under KVKK/GDPR, because a CDN sees visitors' IP addresses before consent):** download `doruva-consent.min.js` and `doruva-consent.min.css` from the [latest release](https://github.com/doruva/doruva-consent/releases/latest), upload them to your site, import `template.tpl`, add your address (for example `https://example.com/assets/*`) under *Permissions → Injects scripts*, and enter the two URLs in the tag.
4. Google tags (GA4, Google Ads, Floodlight) follow the consent state on their own. For other tags (Meta, TikTok, LinkedIn, Hotjar), open *Advanced Settings → Consent Settings → Require additional consent* and add `ad_storage` or `analytics_storage`.
5. Check the result in Preview mode: the *Consent* tab must show every signal as *Denied* under "On-page Default" before a choice.

Categories map to Consent Mode like this: **analytics** → `analytics_storage`; **marketing** → `ad_storage`, `ad_user_data`, `ad_personalization`; **functional** → `functionality_storage`, `personalization_storage`.

Full documentation, the WordPress plugin and a configurator: [doruva.com/urunler/doruva-consent](https://doruva.com/urunler/doruva-consent/) · [github.com/doruva/doruva-consent](https://github.com/doruva/doruva-consent)

## License

The template is licensed under the Apache License 2.0 (required by the Community Template Gallery). The Doruva Consent library is GPL-2.0-or-later.

Made by [Doruva](https://doruva.com).
