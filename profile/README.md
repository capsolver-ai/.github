# CapSolver MCP

Official CapSolver MCP server for Claude Desktop, Cursor, Codex, and other compatible MCP clients. Connect CAPTCHA solving, image recognition, and task management to your AI workflows.

[Explore CapSolver MCP](https://www.capsolver.com/agent-automation/mcp) · [Getting Started](https://docs.capsolver.com/en/guide/mcp/getting-started/) · [Documentation](https://docs.capsolver.com/en/guide/mcp/overview/)

## Get started

Install the standalone MCP package in the Python environment used by your client:

```sh
python -m pip install --upgrade capsolver-mcp
```

Follow [Getting Started](https://docs.capsolver.com/en/guide/mcp/getting-started/) to configure your client, verify the account connection, and run a real image-recognition task. No separate CapSolver Core SDK or Agent Tools package is required.

| Package | What it provides | Resources |
| --- | --- | --- |
| **capsolver-mcp** | CAPTCHA solving, image recognition, task discovery, result retrieval, and request recovery through MCP | [GitHub](https://github.com/capsolver-ai/capsolver-mcp) · [PyPI](https://pypi.org/project/capsolver-mcp/) · [Releases](https://github.com/capsolver-ai/capsolver-mcp/releases/latest) |

## Capabilities

- Submit supported CAPTCHA-solving and image-recognition tasks, inspect their inputs, and retrieve results.
- Check the account connection and recover interrupted requests before creating another paid task.
- Add an optional, separately configured browser service to inspect a page, apply a solution, and check whether the website accepted it.

See [Tools & Coverage](https://docs.capsolver.com/en/guide/mcp/tools-and-coverage/) for supported services and verification status. Available inputs and results depend on the selected task type.

## Documentation

- [Overview](https://docs.capsolver.com/en/guide/mcp/overview/)
- [Getting Started](https://docs.capsolver.com/en/guide/mcp/getting-started/)
- [Tools & Coverage](https://docs.capsolver.com/en/guide/mcp/tools-and-coverage/)
- [Troubleshooting](https://docs.capsolver.com/en/guide/mcp/troubleshooting/)
- [Upgrade from an earlier MCP release](https://github.com/capsolver-ai/capsolver-mcp/blob/main/docs/migration.md)

For new MCP integrations, use the package and documentation above. The former `capsolver-core`, `capsolver-agent`, and AI Hub repositories are archived and are not required by the current MCP package. Their old installation commands and examples should not be used as current MCP setup instructions.

## Other CapSolver resources

- [Official website](https://www.capsolver.com/)
- [API documentation](https://docs.capsolver.com/en/guide/getting-started/)
- [Traditional SDKs and browser extension](https://github.com/capsolver)

## Community

<p>
<a href="https://discord.com/invite/Y2d46nDKwW"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://api.capsolver.com/invite/group/twitter"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
<a href="https://www.linkedin.com/company/capsolver"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.youtube.com/@capsolver"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>
<a href="https://t.me/+2S60dFyiS4VmNzc1"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
<a href="mailto:lola@capsolver.com"><img src="https://img.shields.io/badge/Slack-4A154B?style=for-the-badge&logo=slack&logoColor=white" alt="Slack" /></a>
</p>

## Contact CapSolver

For product questions, account support, and technical assistance, contact [support@capsolver.com](mailto:support@capsolver.com) or open live chat on the [CapSolver website](https://www.capsolver.com/).
