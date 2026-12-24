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

You need [Microsoft Copilot (Premium)](https://learn.microsoft.com/plugins/build-copilot-chat-skills). The skill has been tested there and works.

Microsoft 365 Copilot (Basic) may still let you add the skill, but it won't run. When we tried it, Copilot replied:

> I couldn't load the copilot-memory-auditor skill directly, but I can review the memory information currently available to me.

If you see that message, the review Copilot then offers is its own, not this skill.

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

## Microsoft documentation it aligns to

The audit steps themselves are Adam Fowler's own approach. Microsoft doesn't publish or endorse them. These are the Microsoft pages behind the parts that depend on how Copilot works, checked in December 2026.

| Part of the skill | Microsoft page | What the page says |
| --- | --- | --- |
| What it reviews: saved memories, custom instructions, chat history and work insights | [Personalize what Microsoft Copilot remembers](https://support.microsoft.com/en-us/microsoft-365-copilot/personalize-what-microsoft-365-copilot-remembers) | Describes these as separate types of personalization. Asking "What do you know about me" gives a summary. |
| Checking and deleting saved memories | [Manage memory in Microsoft Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/manage-copilot-memory-in-microsoft-365-copilot) | Saved memories can be deleted one at a time in settings. Turning the feature off doesn't delete them. |
| Treating each type of memory differently | [Manage Copilot personalization and memory](https://learn.microsoft.com/en-us/copilot/manage/copilot-personalization-memory) (for admins) | Deleting a chat doesn't delete memories saved from it. Saved memories, chat history and custom instructions are kept and removed in different ways. |
| The skill file, ZIP layout and who can use it | [Build skills for Microsoft 365 Copilot Chat](https://learn.microsoft.com/plugins/build-copilot-chat-skills) | Sets the `SKILL.md` format, the ZIP layout and the Premium requirement. |
| Uploading the skill | [Create and edit skills with Copilot](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot) | A skill can be uploaded as a `SKILL.md` file or a ZIP. |

The skill also looks at work profile details, such as your role and team, if Copilot can see them. The memory pages above mention profile information only in general terms.

Microsoft can change these features and pages at any time. If something here doesn't match, go by Microsoft's current documentation.

## Licence

[MIT](LICENSE)
