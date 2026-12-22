# Fish Audio privacy policy

Effective date: 2026-10-07. Maintainer/contact: Ace Data Cloud, dev@acedata.cloud.

This plugin sends your API key in an HTTPS Authorization header to `api.acedata.cloud`. It sends the inputs you choose for the selected Fish Audio operation, including prompts, text, settings, reference media URLs and identifiers as applicable. Such inputs may contain personal information if you include it. The API receives ordinary connection metadata, including the Dify server's IP address, and usage information required to operate and bill the service. Voice, persona and custom-model operations, where exposed, send authorized recordings, transcripts and the selected metadata. They may create persistent API-side assets or incur separate training/creation charges. For help managing or removing saved voices and models, contact dev@acedata.cloud.

The plugin's only direct API recipient is Ace Data Cloud. API processing, retention and service providers follow the [Ace Data Cloud privacy policy](https://platform.acedata.cloud/privacy). The API can fetch the reference URLs you provide. When you set an optional callback URL, the API can POST the task result and output links to that destination. Use an endpoint you control or trust. It returns public result fields and output links to Dify. Dify may fetch or render the links under your deployment's policies.

The plugin excludes credentials, private stored request bodies, account/routing metadata and raw service-error details from normalized outputs. It has no database, telemetry or additional persistent storage. Dify handles credential storage, workflow histories and downstream rendering. The plugin does not promise API-side zero retention.

Only submit content and recordings that you are authorized to process. Remove the credential from Dify or revoke it in the Ace Data Cloud console to stop use. Contact dev@acedata.cloud for API data questions and your Dify administrator for local history.
