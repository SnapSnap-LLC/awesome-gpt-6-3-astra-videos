# Awesome GPT-6.3 Astra Skills

Agent Skills for scripting, animating, and reviewing videos with GPT-6.3 Astra in Codex. The catalog includes short-form scripts, audio review, code-rendered films, and tools for building product demos.

[Browse video Skills on Launchry](https://launchry.dev/skills?utm_source=github&utm_medium=referral&utm_campaign=awesome_gpt_6_3_astra_skills) · [OpenAI's GPT-6.3 Astra release](https://openai.com/index/introducing-gpt-6-3-astra/)

## Launchry product demos

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://launchry.dev/skills/launchry-cold-start?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_gpt_6_3_astra_skills"><img src="assets/readme/launchry-cold-start.webp" alt="Product Demo Film preview" width="100%"></a><br>
      <a href="https://launchry.dev/skills/launchry-cold-start?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_gpt_6_3_astra_skills"><strong>Product Demo Film</strong></a><br>
      <sub>Free</sub><br>
      Turn one product action and its visible result into a short demo.
    </td>
    <td width="33%" valign="top">
      <a href="https://launchry.dev/skills/launchry-code-diff-to-interface?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_gpt_6_3_astra_skills"><img src="assets/readme/launchry-code-diff-to-interface.webp" alt="Code Diff to Interface preview" width="100%"></a><br>
      <a href="https://launchry.dev/skills/launchry-code-diff-to-interface?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_gpt_6_3_astra_skills"><strong>Code Diff to Interface</strong></a><br>
      <sub>Paid</sub><br>
      Show how a small code change affects the interface.
    </td>
    <td width="33%" valign="top">
      <a href="https://launchry.dev/skills/launchry-command-to-proof?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_gpt_6_3_astra_skills"><img src="assets/readme/launchry-command-to-proof.webp" alt="Command to Proof preview" width="100%"></a><br>
      <a href="https://launchry.dev/skills/launchry-command-to-proof?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=awesome_gpt_6_3_astra_skills"><strong>Command to Proof</strong></a><br>
      <sub>Paid</sub><br>
      Follow a typed command through to the playable output.
    </td>
  </tr>
</table>

Previews are from the Launchry catalog.

## Skills with GPT-6.3 Astra evidence

| Skill | What it does | GPT-6.3 Astra evidence |
| --- | --- | --- |
| [Vertical Video Script](https://github.com/viewgum/gpt-6.3-video-script-skill/blob/main/skills/vertical-video-script/SKILL.md) | Writes and checks short-form scripts for Reels, TikTok, and Shorts. | ViewGum publishes a [script and checker report from an Astra 6.3 run in Codex](https://github.com/viewgum/gpt-6.3-video-script-skill/blob/main/examples/first-dental-cleaning.md). |
| [Astra AV](https://github.com/akashp1712/astra-av/blob/main/SKILL.md) | Reviews recordings for problems such as interruptions, dead air, and visual defects in recorded UI flows. | The maintainer's [CLI documentation](https://github.com/akashp1712/astra-av) specifies `gpt-6.3-astra`. The CLI sends recordings to OpenAI and requires an API key for live review. |
| [Code to Video (C++)](https://github.com/petergpt/cpp-3d-styles/blob/main/skills/code-to-video-cpp/SKILL.md) | Finds a rendering style and adapts editable C++ examples into a new film. | The Skill specifies GPT-6.3 Astra with the Video Tool plugin for picture and sound review. |
| [OpenAI Docs](https://github.com/openai/skills/blob/main/skills/.curated/openai-docs/SKILL.md) | Looks up official API guidance and helps migrate a project. | OpenAI's [GPT-6.3 migration guide](https://developers.openai.com/api/docs/guides/latest-model#migrating-from-gpt-62-astra) recommends it for moving to `gpt-6.3-astra`. |

## General video Skills for Codex

| Skill | What it does | Upstream setup |
| --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes/blob/main/skills/hyperframes/SKILL.md) | Authors HTML-based video compositions that can render to MP4. | [HyperFrames with Codex](https://github.com/heygen-com/hyperframes/blob/main/docs/guides/with-codex.mdx) |
| [Remotion Best Practices](https://github.com/remotion-dev/skills/blob/main/skills/remotion-best-practices/SKILL.md) | Guides video composition and animation in React. | [Remotion Skills](https://github.com/remotion-dev/skills) |
| [Remotion Captions](https://github.com/remotion-dev/skills/blob/main/skills/remotion-captions/SKILL.md) | Handles transcript timing, caption styling, and subtitles in a Remotion project. | [Remotion Skills](https://github.com/remotion-dev/skills) |

Open the upstream Skill and follow its setup instructions, then choose **GPT-6.3 Astra** in Codex. Sources checked on 2026-12-12. The catalog records publisher documentation and examples. Each publisher maintains its own Skill and license.

## Examples and prompts

- Watch the film highlighted in the [OpenAI launch video](https://www.youtube.com/watch?v=i-dwTuumiPA).
- Browse creator credits, original posts, and shared prompts in [Yihui's Astra 6.3 video gallery](https://github.com/yihui-dev/awesome-gpt-astra-6-3).
- Try Astra on audiovisual reference clips using [Sound & Motion](https://github.com/az9713/GPT-6.3-Astra-video-audio-understanding).

## Submit a Skill

[Suggest a Skill](https://github.com/SnapSnap-LLC/awesome-gpt-6-3-astra-skills/issues/new?template=submit-skill.yml) with its upstream link and a short description of what it helps someone do. If you ran it with GPT-6.3 Astra, add a public example or a link to the model-specific instructions. Maintainers can [add a first-party Skill](skills/).

## Credits

Launchry previews come from the [SnapSnap GPT-6.2 Sol gallery](https://github.com/SnapSnap-LLC/awesome-gpt-6-2-sol-videos). Third-party Skills are credited and linked to their maintainers. [Source notes](SOURCES.md) record what was checked for this catalog.
