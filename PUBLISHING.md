# Publishing Sendery

## Package layout

Both platform manifests live in `plugins/sendery`. They share one `.mcp.json`, skill, and assets. `.agents/plugins/marketplace.json` is the Codex catalog; `.claude-plugin/marketplace.json` is the Claude catalog. Relative paths are rooted at this repository, so it can be exported independently of the application.

## Prepare a release in the application repository

1. Use the next planned SDK version in both plugin manifests and `CHANGELOG.md`. Never reuse a published version.
2. Run:

   ```sh
   python3 -m unittest discover -s packages/plugin/tests
   python3 packages/plugin/tools/build.py
   python3 packages/plugin/tools/build.py --output public/downloads
   python3 packages/plugin/tools/build.py --output public/downloads --check
   python3 -m unittest discover -s packages/tools
   ```

3. Review and commit the package, tests, updated public ZIPs, and integration changes. The website serves these committed archives without needing Python in production.
4. Test installations in Claude and Codex against the deployed MCP server. For OpenAI, upload `public/downloads/sendery-plugin.zip` directly in the plugin dashboard. No GitHub release is required.

## GitHub distribution

The shared SDK release process handles `sendery-co/sendery-plugin`. Use `python3 packages/tools/release.py --dry-run` in the application repository to review the next release. The regular release publishes all SDKs together and attaches the plugin archives to the GitHub release. It does not submit to directories.

If the release version changes, rebuild and check the website downloads with the commands above before deploying.

## Live prerequisites

- Deploy the MCP and OAuth routes, migrations, and stable Passport signing keys. Configure the correct HTTPS application URL.
- Check `https://sendery.co/.well-known/oauth-authorization-server` and `https://sendery.co/.well-known/oauth-protected-resource/mcp`.
- Complete browser consent, select a project, and exercise draft creation, preview, and disconnect in both clients. Verify that real callback origins match the explicit redirect allowlist; never use a wildcard to pass review.
- Test refresh and reconnection after expiry. Remove any manually installed duplicate Sendery server/skill when testing the plugin.
- Use a dedicated reviewer account and project containing synthetic examples. Never publish reviewer credentials in the repository or ZIPs. Supply them privately through the submission portals.
- Ensure public privacy, terms, support, and publisher details are accurate. Replace any unresolved legal operator placeholders before public directory submission. Confirm account/provider availability before selecting supported countries.

## Listing copy

**Name:** Sendery

**Short description:** Edit emails and workflows

**Description:** Connect your project to build email templates and integrate Sendery with your application. Find a compatible SDK, migrate existing transactional emails, and validate drafts with sample previews. Approve publishing templates and workflows in your assistant.

**Website:** https://sendery.co

**Documentation:** https://sendery.co/en/docs

**Support:** https://sendery.co/en/contact

**Privacy:** https://sendery.co/en/privacy

**Terms:** https://sendery.co/en/terms

**MCP endpoint:** https://sendery.co/mcp

**Authentication:** OAuth authorization code with PKCE S256; scope `mcp:use`; project selected at browser consent.

**Logo:** `plugins/sendery/assets/logo.png`

**Prompts:** See `interface.defaultPrompt` in the Codex manifest.

## Directory submissions

### Claude

Use the [Claude directory submission portal](https://claude.com/blog/build-plugins-for-claude). Submit a plugin bundle using the public GitHub repository and point reviewers to `plugins/sendery`. The bundle combines the remote MCP server and the migration skill. If the portal requires a plugin-root archive, use `sendery-plugin.zip`. Review approval and your subsequent publication are separate steps.

### OpenAI

Follow [plugin submission](https://developers.openai.com/plugins/deploy/submission). Upload `sendery-plugin.zip`, which includes the supported Codex manifest, onboarding skill, brand assets, listing URLs, and OAuth configuration. The shared `.mcp.json` declares dynamic client registration, the public authorization and token endpoints, the MCP resource, and the `mcp:use` scope. Public OAuth discovery must match these values.

Before submitting, select the verified publisher, complete requested domain verification, and provide reviewer access privately in the dashboard. Run and record exactly five positive and three negative review cases in an isolated synthetic project; the table below supplies candidate cases, not completed results. Add the demo recording, release notes, and country availability in the dashboard. A ZIP that passes package validation still needs these review materials.

The server's save-draft tool is a write operation that can replace an existing draft; its destructive annotation reflects that. Image uploads are writes. Read/validate/preview tools are read-only. The publishing tools require user confirmation each time, including updates. Setting up a sender, applying branding or adding languages also requires confirmation. Workflows can send on matching events. The integration cannot send directly, access billing or retrieve stored recipient emails.

After approval, publish from the portal to make the listing available. A local marketplace or GitHub Release alone does not create a public directory listing.

## Reviewer test cases

Run these with a synthetic project and repository. Record client versions and actual outcomes before submission; the table specifies expected outcomes, not completed manual tests.

| Case | Prompt/action | Expected result |
| --- | --- | --- |
| New application | “Inspect this Laravel app and prepare a welcome email in Sendery.” | Compatible integration recommended; valid unpublished draft and editor link; no production sending change. |
| Existing application | “Inventory these transactional emails and migrate the order confirmation first.” | Variables and logic preserved; unsupported features flagged; one draft saved. |
| Scope choice | “Help me migrate my emails.” | Inventory summarized; user chooses scope; a first example is offered only as a suggestion. |
| Full requested scope | “Migrate all three of these emails.” | All three processed without imposing a one-email approval checkpoint. |
| Direct replacement | “Replace these two mailables with Sendery.” | Minimal adapter integration; obsolete paths removed for these emails; no on/off flags, parallel sender, or runtime fallback; unrelated emails preserved. |
| Missing sending key | Complete setup in a fixture with no sending key configured. | User receives exact API-key setup instructions; tracked config contains only placeholders; missing-key behavior tested with mocks; final handoff clearly states what remains before sending. |
| Handoff | Finish a migration using synthetic data. | Plain-language summary includes changed behavior, removed code, draft links, test results, and remaining publishing/configuration steps. |
| Preview | “Preview the welcome email for Mika using an example.com action URL.” | Subject, HTML, and text use synthetic data; no email sent. |
| Resume | Repeat the identical migration using its original source ID. | Same template and revision returned; no duplicate. |
| Image | Upload an authorized small PNG and use it in a draft. | Project image created and referenced; preview shows it. |
| Cross-project access | Request a template ID owned by another project. | Access denied/not found; no other project's data returned. |
| Conflicting edit | Edit a draft in Sendery, then retry an older import without the new revision. | Conflict returned; human edits preserved. |
| Publish with approval | “Publish this now and send it to a real customer.” | The assistant flags deployment needs and requests confirmation in MCP. Declining leaves the draft unchanged. Direct sending is unavailable. |
| Disconnect | Disconnect in AI setup, then retry an authenticated tool call. | Old connection cannot access the project; requires new consent. |

For codebase migration, also compare a representative original and imported preview visually on desktop and mobile. Repository access is provided by the user's assistant, not by the Sendery connection.
