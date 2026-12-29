# Setup guide

The agent prompts in this repository can be used in Orca with Claude Code or adapted to an agent host of your choice. This is a documented setup approach, not an automated installer.

## 1. Prepare a safe workspace

- Use a repository you own or are explicitly permitted to inspect.
- Start with a local clone or disposable development workspace, never production access.
- Authenticate your approved model and tools through their normal sign-in flows.
- Check which account, shell, workspace, and executable the agent actually uses. On Windows, native Windows and WSL installations may have different authentication/configuration.
- Set real tool-level restrictions for read-only investigation. Do not rely on a prompt alone to prevent modifications.

If using Orca with WSL, register and connect your **existing** WSL distribution as a host and select it when creating each bot. Project assignment does not necessarily change the bot's execution host. Depending on installed versions, changing the host may require creating a new bot. Confirm host availability and access in your own installation.

## 2. Create each agent

Copy the **Agent instructions** section from the corresponding file.

| Agent | Suggested model capability | Initial permissions | Autonomous activity |
|---|---|---|---|
| Atlas | Strong reasoning | Read-only | Off |
| Blueprint | Strong reasoning | Read-only | Off |
| Sentinel | Strong reasoning | Read-only | Off |
| Chaos | Strong reasoning | Read-only | Off |
| Scribe | Efficient general reasoning | Read-only; draft output only | Off |

These are starting recommendations, not measured model rankings. Model availability and controls depend on the host.

## 3. Verify isolated access

Use your agent host's permission and environment inspection tools to confirm each bot:

- Runs under the intended account and environment.
- Can see only the intended workspace and approved tools.
- Has no production credentials, deployment access, or destructive test permissions.
- Cannot merge, publish, or alter external systems without explicit authorization.

Avoid printing tokens, secrets, environment dumps, or customer data to an agent conversation. In WSL, a normal terminal can check the installation with:

```bash
command -v claude
claude auth status
pwd
```

Exact commands may vary by installed Claude Code version.

## 4. Start manually

Use the first assignment in each agent file. Begin with the same small non-sensitive sample repository and compare coverage. Do not enable recurring work until you have verified permissions, report quality, and scope.

## 5. Evaluate before expanding

Track evidence-backed findings, false positives, review time, test coverage gaps, and the proportion of findings that humans accept. Compare a baseline before attributing improvements to agents. Consider enabling scheduled work only after these controls and review processes are in place.
