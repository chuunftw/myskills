# My Codex skills

| Skill | Source | Installed version or matching revision |
| --- | --- | --- |
| `gpt-council` | This repo | [Local](skills/gpt-council/SKILL.md) |
| `clean-user-facing-text` | [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | [8320bad2](https://github.com/guillaumemeyer/watermarks-remover/tree/8320bad225839afca084be0673464ff345dc3f3a/skills/clean-user-facing-text) |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | 4.0.0 · [a32f2440](https://github.com/blader/humanizer/tree/a32f24407364c74c812b43c15926d638bee1e072) |
| `find-skills` | [vercel-labs/skills](https://github.com/vercel-labs/skills) | [b716f9dc](https://github.com/vercel-labs/skills/tree/b716f9dc2ba36b6aa8f0080615e5a3a6caeac63b/skills/find-skills) |
| `literature-review` | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 1.11 · [157fc7be](https://github.com/K-Dense-AI/scientific-agent-skills/tree/157fc7be3a4b6784821be0b58fa19d69b26990e0/skills/literature-review) |
| `unslop` | [heydamir/unslop](https://github.com/heydamir/unslop) | [896748a3](https://github.com/heydamir/unslop/tree/896748a3220f50b16070b065941d9abba9e9b4f3/skills/unslop) |
| `karpathy-guidelines` | [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | — |
| `code-review-and-quality` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | — |
| `resume-tailor` | [paramchoudhary/resumeskills](https://github.com/paramchoudhary/resumeskills) | [74ae19e7](https://github.com/paramchoudhary/resumeskills/tree/74ae19e7c62b0516d1c298328e5544976c12da5d/skills/resume-tailor) |
| `resume-ats-optimizer` | [paramchoudhary/resumeskills](https://github.com/paramchoudhary/resumeskills) | [74ae19e7](https://github.com/paramchoudhary/resumeskills/tree/74ae19e7c62b0516d1c298328e5544976c12da5d/skills/resume-ats-optimizer) |
| `resume-formatter` | [paramchoudhary/resumeskills](https://github.com/paramchoudhary/resumeskills) | [74ae19e7](https://github.com/paramchoudhary/resumeskills/tree/74ae19e7c62b0516d1c298328e5544976c12da5d/skills/resume-formatter) |
| `cover-letter-generator` | [paramchoudhary/resumeskills](https://github.com/paramchoudhary/resumeskills) | [74ae19e7](https://github.com/paramchoudhary/resumeskills/tree/74ae19e7c62b0516d1c298328e5544976c12da5d/skills/cover-letter-generator) |
| Pstack | [backnotprop/pstack](https://github.com/backnotprop/pstack) | [8dc8b6a4](https://github.com/backnotprop/pstack/tree/8dc8b6a4d148e04599f0f09ea5043e7a8f87a343/skills) |
| Ponytail | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | [c0184881](https://github.com/DietrichGebert/ponytail/tree/c01848810e995f356b91dfcf5d1d24fa8c5dda67/skills) |
| `thermo-nuclear-code-quality-review` | [cursor/plugins](https://github.com/cursor/plugins) | [0e62c982](https://github.com/cursor/plugins/tree/0e62c9820c8b4a4b755e5fd3d7942635298fdd4d/cursor-team-kit/skills/thermo-nuclear-code-quality-review) |

## Install

With Node.js installed, run the line for the skill you want. Each command installs the latest version globally for Codex.

```sh
npx skills add chuunftw/myskills --skill gpt-council -a codex -g
npx skills add guillaumemeyer/watermarks-remover --skill clean-user-facing-text -a codex -g
npx skills add blader/humanizer --skill humanizer -a codex -g
npx skills add vercel-labs/skills --skill find-skills -a codex -g
npx skills add K-Dense-AI/scientific-agent-skills --skill literature-review -a codex -g
npx skills add heydamir/unslop --skill unslop -a codex -g
npx skills add multica-ai/andrej-karpathy-skills --skill karpathy-guidelines -a codex -g
npx skills add addyosmani/agent-skills --skill code-review-and-quality -a codex -g
npx skills add paramchoudhary/resumeskills --skill resume-tailor -a codex -g
npx skills add paramchoudhary/resumeskills --skill resume-ats-optimizer -a codex -g
npx skills add paramchoudhary/resumeskills --skill resume-formatter -a codex -g
npx skills add paramchoudhary/resumeskills --skill cover-letter-generator -a codex -g
npx skills add backnotprop/pstack -a codex -g
npx skills add DietrichGebert/ponytail --skill '*' -a codex -g
npx skills add https://github.com/cursor/plugins/tree/main/cursor-team-kit/skills/thermo-nuclear-code-quality-review -a codex -g
```

For Pstack, select the skills you want. If you already have `unslop`, deselect it to keep your installed copy.
