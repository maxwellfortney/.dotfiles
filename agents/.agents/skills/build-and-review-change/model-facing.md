# Changing text a model reads

This covers prompts, tool names, descriptions and inputs, errors returned to a model, AGENTS.md files and skills. If a change has both code and model-facing text, review the code with SKILL.md and the text with this file.

**How much applies.** A typo skips this file, unless fixing it changes the meaning. A small wording change can skip the several drafts, but the owner still sees before and after, and it is still tested.

## 1. Start from real runs

Show what the model did and what it should have done. Then decide whether text is the right fix, or whether the tool or code should change. New text has no past runs, so list the situations it must handle.

## 2. Draft

1. Have several models draft separately from the same facts.
2. Show the owner the drafts without model names, in exact wording and in place in the full text.
3. To combine drafts, take one as the base and borrow only specific better lines. The result should not be longer than the base.

## 3. Review

Both default reviewers check the final text against these questions, separately:

- Does another rule already say this, or contradict it?
- Is it general, or written for one example?
- Does it fit the existing structure?
- What can be removed?
- Does a fresh model read it as meant? Give it only the text and a few situations, and ask what it would do.
- What else could it change?

## 4. Test old against new

Run both versions on the same real cases, including ones that already worked. For new text, compare against having none. Run one or two before paying for more, and remove private data from cases first. The judge must not know which version is which.
