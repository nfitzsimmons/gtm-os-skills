# positioning-insight

A free skill that builds a defensible positioning for a product or company, then tries to kill it before you ship it. Part of [gtm-os-skills](../../README.md).

Ask a model to "write our positioning" and you get a paragraph that would read as true for any company in the category. Nothing in it was tested against a competitor, a buyer's own words, or a skeptic. `positioning-insight` works through what a good product marketer does, in order, and puts the attack on the position in the middle of the process instead of after launch.

## What it does

1. **Maps the field.** Profiles the real alternatives on one fixed template, including "do nothing" and "build it ourselves with Claude." Names the market's state, then counts which claims every competitor already makes, so table stakes can't pass for differentiation.
2. **Audits the inside.** Separates real differentiators from table stakes and roadmap wishes, mines the exact words customers use, and drops any claim without proof.
3. **Lays out the bets.** Two to four genuinely different positions on one comparison canvas, each with its anchor, hero line, and risks, and a recommendation you can overrule.
4. **Red-teams the winner.** Substitution, so-what, believability, the swap-the-logo test, the guarantee test, and a sacrifice test. When it's unclear, the attacker wins.
5. **Writes the framework.** A positioning statement, three proof pillars in customer language, what you deliberately don't claim, where it could still leak, and a clarity ladder it has to pass from one word to one paragraph.

It also reads other companies. Point it at a competitor or a company you're interviewing with, and Phase 4 becomes their apparent position, where it leaks, and the question that exposes the leak.

## Install

**Claude Code.** Drop the folder into your skills directory:

```bash
git clone https://github.com/nfitzsimmons/gtm-os-skills.git
cp -r gtm-os-skills/skills/positioning-insight ~/.claude/skills/positioning-insight
```

It triggers on "position this product," "what's our positioning," "where do we win," or "how does this company position itself."

**Claude.ai or ChatGPT Projects.** Open `SKILL.md`, copy everything below the frontmatter, and paste it into your project's custom instructions. Upload both files in `references/` to the project's knowledge, plus whatever you have on the product: a messaging doc, call notes, reviews.

## When to use it

Use it before a launch, a website rebuild, a new category bet, or the first 90 days in a marketing role. It also makes strong interview prep, because you'll arrive with a read of the company's positioning that holds up to their questions.

Run [trust-check](../trust-check) on the competitor claims when the framework is headed somewhere public. Run [copy-grader](../copy-grader) on the hero line once the framework is done.

## Credit

The options canvas comes from matteotitta/repo-structure-in-house. The competitor profile template comes from Corey Haines's marketingskills, with benchmark rules from affaan-m/ecc. The saturation count, the sacrifice test, and the named-trap method come from Scott King's b2b-pmm-skills and Stefanos Karakasis's Product-Marketing-Skills. All are MIT licensed, and each file names what it adapted.

## License

MIT. Take it, change it, ship it.
