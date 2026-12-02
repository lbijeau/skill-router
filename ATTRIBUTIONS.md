# Attributions

skill-router generates agents from third-party skills repositories. This
repository itself **contains and redistributes no third-party skill
content** — each repo is cloned at install time (with its own LICENSE
file intact) for the operator's private use, and the generated agent
definitions reference skills by name and local path only.

These projects are the entire reason this tool exists. If you use the
generated personas, check out the upstream repos directly:

| Manifest entry | Upstream repository | License |
|---|---|---|
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | MIT |
| `mattpocock` | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| `i-have-adhd` | [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | MIT |
| `security-audit` | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | MIT |
| `superpowers` | [obra/superpowers](https://github.com/obra/superpowers) | MIT |
| `diagram-design` | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | MIT |
| `humanizer` | [blader/humanizer](https://github.com/blader/humanizer) | MIT |
| `graphify` | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Apache-2.0 (also offers MIT) |
| `addyosmani` | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | MIT |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 |
| `anatomy` | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | MIT |
| `taste-skill` | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | MIT |
| `hallmark` | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | MIT |
| `claude-bughunter` | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | MIT (code); CC-BY-4.0 (content) |
| `rust-anything` | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | MIT or Apache-2.0 |
| `openmotion` | [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | Apache-2.0 |
| `last30days` | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | MIT |
| `godogen` | [htdt/godogen](https://github.com/htdt/godogen) | MIT |
| `archify` | [tt-a1i/archify](https://github.com/tt-a1i/archify) | Apache-2.0 (see its NOTICE and third-party notices) |

Licenses were verified against the `LICENSE` files present in each clone
(2026-10-04; the last six rows 2026-12-01/02). Re-verify with `./install.sh update` if you add or swap
repos. All current dependencies are permissive (MIT / Apache-2.0, plus
CC-BY-4.0 for `claude-bughunter`'s content, which requires attribution);
none are copyleft. If a future manifest entry brings a copyleft or unlicensed
repo, stop and read its terms before installing — an entry with **no
license file** means default copyright: fine to clone for personal use,
but do not redistribute its content.

If you distribute skill-router itself, note that it does not convey any
rights to the upstream skill content; each upstream license governs that
material.
