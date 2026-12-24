# Copilot Memory Auditor

A skill for Microsoft 365 Copilot that reviews what Copilot remembers about you and helps you clean it up, one approved change at a time.

> This is a community-made skill. It is not an official Microsoft tool and is not endorsed or supported by Microsoft.

## What it does

- Reviews the personalization it can access: saved memories, custom instructions, work profile, chat history inferences and work insights.
- Flags anything wrong, outdated, duplicated, contradictory or not worth remembering.
- Gives you the full assessment before suggesting any cleanup.
- Works through the recommendations one at a time and is instructed to ask before each change.
- Tells you what it couldn't access or verify.

## Limitations

- Copilot can't always list or edit every type of memory, so the assessment may not be complete. Where it can't make a change, the skill points you to the setting so you can do it yourself.
- Copilot may not be able to confirm that a memory was deleted or changed. Check **Manage saved memories** yourself after a cleanup.

## Requirements

[Microsoft's documentation](https://learn.microsoft.com/plugins/build-copilot-chat-skills) says skills need Microsoft Copilot (Premium). In a test on Microsoft 365 Copilot (Basic), the skill uploaded, but Copilot said it couldn't load it and offered a general memory review instead.

Microsoft also says skills aren't supported in tenants that use Microsoft Purview Information Barriers.

## Install

1. Download [copilot-memory-auditor.zip](https://github.com/adamfowlerit/m365-copilot-memory-auditor/raw/main/copilot-memory-auditor.zip). Don't unzip it.
2. Open [Microsoft 365 Copilot](https://copilot.cloud.microsoft/chat) and select **Plugins**.
3. Select **Add**, then **Upload**, and choose the ZIP.

If you don't see **Plugins**, Microsoft's [support page](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot) describes another route: right-click **Agents**, choose **More agents**, then **Add** > **Upload skill**.

Use the ZIP linked above, not GitHub's **Code > Download ZIP**. Copilot needs `SKILL.md` at the top level of the ZIP, and GitHub's download puts it inside folders.

A skill is a set of instructions to Copilot, so read [SKILL.md](copilot-memory-auditor/SKILL.md) before you install it.

## Use

Select the skill in Copilot Chat, or ask something like:

> Audit my Copilot memory

To check your saved memories yourself, go to **Settings and more (...)** > **Chat settings** > **Personalization** > **Manage saved memories**.

## Files

| Path | What it is |
| --- | --- |
| `copilot-memory-auditor.zip` | The ZIP to upload to Copilot |
| `copilot-memory-auditor/` | The same files, unpacked so you can read them |

## Microsoft documentation

- [Manage memory in Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/manage-copilot-memory-in-microsoft-365-copilot)
- [Personalize what Microsoft Copilot remembers](https://support.microsoft.com/en-us/microsoft-365-copilot/personalize-what-microsoft-365-copilot-remembers)
- [Manage Copilot personalization and memory (for admins)](https://learn.microsoft.com/en-us/copilot/manage/copilot-personalization-memory)

## Licence

[MIT](LICENSE)
