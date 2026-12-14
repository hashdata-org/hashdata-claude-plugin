# Hashdata for Claude

Hashdata is a platform for digital forms, checklists and inspections, with response analysis and action plans. This
plugin connects Claude to your Hashdata spaces and adds skills that teach Claude to use them well. You sign in with your
own Hashdata account, and every request runs with your Hashdata roles and access rules.

## What it does

| You can ask Claude to | Skill |
|-----------------------|-------|
| Tell you what Hashdata can do and which spaces you can use | `hashdata-get-started` |
| Create, change, publish or delete forms and checklists, with required answers, photos, visibility rules and formulas | `hashdata-build-forms` |
| Answer questions about collected data: counts, rates, scores, trends and non-conformities, or export responses as a PDF | `hashdata-analyze-responses` |
| Record, correct, verify or delete responses on your behalf | `hashdata-record-responses` |
| Follow up on action plans: overdue actions, who is responsible, rescheduling and recording progress | `hashdata-action-plans` |

Claude shows what it is about to save and asks for your confirmation before it changes or deletes anything.

## Requirements

- A Hashdata account.
- A space with AI / MCP access turned on, in the space's Integrations page.
- A Hashdata plan that includes AI / MCP access.
- The Hashdata roles each action needs. For example, creating forms requires the role to manage forms.
- On Claude Team or Enterprise, an administrator must allow the plugin or the connector first.

## Getting started

1. Install the plugin.
2. In Connectors, connect Hashdata and sign in with your Hashdata account.
3. Review the permissions and approve them.
4. Ask Claude something, for example:
   - "What can Hashdata do for me?"
   - "Summarize last month's results of my inspection form."
   - "Create a store audit checklist with a photo required on non-compliant answers."
   - "Which corrective actions are overdue, and who is responsible?"

## If something does not show up

- A space is refused: AI / MCP access is off for it, or its plan does not include it. A space manager can change this in
  the space's Integrations page.
- An action is not available: you probably unticked its permission on the consent screen. Go to Settings, Connectors,
  Hashdata, disconnect, then connect again with every permission ticked. Unticking a permission blocks only that action.
- An action is refused for you: your Hashdata role does not allow it. Ask a space manager.

## Data and privacy

Claude's calls go only to the Hashdata server, with your own roles. What Claude reads from Hashdata appears in your
conversation. See the [privacy policy](https://www.hashdata.app/politica-de-privacidade). For help, see the
[Hashdata documentation](https://docs.hashdata.app/en/).

## Turning it off

- Uninstall the plugin in Claude.
- Revoke the app under Connected apps in Hashdata.
- A space manager can turn AI / MCP access off for the whole space.

## License

MIT, see `LICENSE`.
