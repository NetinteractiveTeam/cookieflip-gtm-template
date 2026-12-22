Cookieflip Consent Mode

This tag template connects a Cookieflip banner to the Google Tag Manager consent APIs in a web container. It requires the Cookieflip loader and does not install a banner by itself.

Installation

1. Download template.tpl. In a copy of your web container, open Templates, add a new tag template, open the menu and choose Import. Review the code and permissions. Run the four tests in the template editor.
2. Save the template. Create one tag from it and use Consent Initialization on all pages. Check for other tags that set a default consent state.
3. Add data-cookieflip-gtm="template" to the single Cookieflip loader before it runs. This selects the template as the consent bridge. Place the loader before optional tags.
4. Configure the consent checks and triggers for each tag. A Google consent state does not automatically block every third-party script.
5. Use Tag Assistant on a test site. Check the initial visit, rejection, analytics only, full acceptance, withdrawal and a reload. Review the consent state and the actual requests before publishing.

How it works

The template sets analytics_storage, ad_storage, ad_user_data, ad_personalization, functionality_storage and personalization_storage to denied and security_storage to granted. It then reads a stored state from cookieflipSignals if one is available. The cookieflipNotify callback updates the state after a visitor changes a choice.

The template needs write permission for the seven consent types. It reads cookieflipSignals. The setInWindow API needs read and write permission for cookieflipNotify. Neither key grants permission to execute a global function. The template makes no network requests and writes no cookies. The separate Cookieflip service and tags on your site have their own data flows.

Troubleshooting

If defaults arrive too late, confirm that the tag fires once on Consent Initialization. If updates never arrive, confirm that template mode is active, the website ID is correct and a cache plugin has not delayed the loader. If you have to roll back, restore the previous container version and the previous loader mode together.

Documentation and support

https://cookieflip.com/developers#google
https://cookieflip.com/privacy

Report issues in this repository. Include the browser, reproduction steps and expected consent state. Remove account data, visitor identifiers, tokens and container exports from public reports.

Copyright 2026 Netinteractive sp. z o.o.
Distributed under the Apache License, Version 2.0. See LICENSE.
