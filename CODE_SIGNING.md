# Code signing policy

Codex Quota is an independent Windows fork. No signing provider has approved
this project. Current artifacts are unsigned. This policy describes the
requirements for future signed releases.

* Source and build scripts are public on [quota-release](https://github.com/RodrigoEmploy/codex/tree/quota-release-178-r2).
* [RodrigoEmploy](https://github.com/RodrigoEmploy) is the sole maintainer,
  reviewer of external contributions and proposed release approver.
* Require MFA on GitHub and the signing service before enabling signing.
  Review upstream changes, dependencies, workflow and the fork diff.
  Approve each signing request manually against a reviewed commit and tag.
* Only CI builds from the reviewed source may be submitted. Require product
  name Codex Quota and matching versions for every executable. Verify
  Authenticode signatures after signing and regenerate checksums before release.
  Never distribute a preview as a signed build.

## Privacy

The fork adds no telemetry. It shares upstream Codex settings and credentials.
Remote models receive prompts and selected workspace or tool context.
Configured MCP servers, tools and telemetry may send data to other services.
Review configuration and provider policies before use. See the
[OpenAI privacy policy](https://openai.com/policies/privacy-policy/) and
[Codex security documentation](https://developers.openai.com/codex/security/).
Do not include credentials or private sessions in issue reports.
