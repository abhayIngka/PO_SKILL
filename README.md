# Product Owner Agent

A Product Owner persona and skill covering the full delivery workflow, from PRD to post-release review.

```
.github/
  agents/product-owner.agent.md          # the persona
  skills/product-owner/
    SKILL.md                             # workflow overview and rules
    references/                          # 14 steps + definitions.md
    assets/                              # templates
```

**Flow:** PRD → Epic → Stories → Refinement → Prioritization → Sprint Planning → Development → Tracking → Validation → Release → Stakeholder Updates → Production → Post-Release Review

**Story status:** Backlog → Ready → In Progress → In Review → Built → Testing → Done

## Install and verify the Product Owner plugin

Sign in to GitHub Copilot with an account that has access to [abhayIngka/PO_SKILL](https://github.com/abhayIngka/PO_SKILL). Follow the steps for your client.

### VS Code

1. Open the Command Palette (`Ctrl+Shift+P` on Windows and Linux, or `Cmd+Shift+P` on macOS).
2. Select **Chat: Install Plugin from Source**.
3. Enter `https://github.com/abhayIngka/PO_SKILL` and confirm the installation.

To verify, run **Chat: Open Customizations** from the Command Palette. Under **Plugins**, confirm that `product-owner` is enabled.

### GitHub Copilot CLI

Run the following command to check whether the plugin is installed:

```sh
copilot plugin list
```

If `product-owner` is not listed, add the marketplace and install the plugin. Skip the first command if you already added `po-skill`.

```sh
copilot plugin marketplace add abhayIngka/PO_SKILL
copilot plugin install product-owner@po-skill
```

Run `copilot plugin list` again. Confirm that `product-owner@po-skill` appears in the list.

### GitHub Copilot app

1. Select **Customize** in the sidebar.
2. Open marketplace settings next to the marketplace dropdown.
3. Add `https://github.com/abhayIngka/PO_SKILL`.
4. Under **Browse**, search for `product-owner` and select **Install**.

To verify, open **Customize > Installed** and confirm that `product-owner` is enabled.

### Try the agent

Start a new chat in another project. Select `product-owner` from the agent picker and enter this prompt:

> Draft two user stories for password reset. Include acceptance criteria for each story.
