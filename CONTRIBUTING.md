# Contributing

This list is for things that change what tokens end up in a model's context window. If an entry does not do that, it belongs somewhere else.

## Entry format

One line, exactly like this:

```markdown
- [Name](https://example.com) - What it does, in one sentence, no marketing adjectives.
```

Lowercase "a" for the description start is fine. No trailing period on the name. Keep the description under about 15 words.

## Rules

1. **The link must resolve.** Check it before you open the pull request. Dead links get removed without discussion.
2. **No fabricated citations.** If you are not certain a paper exists with that exact title, describe the concept instead. A concept entry with no link is more useful than a confident link to nothing.
3. **No vendor pitches.** A hosted product is welcome if it is genuinely useful for context engineering. A landing page for a series A is not.
4. **One entry per pull request** unless you are fixing formatting across the file.
5. **Put it in the right section.** If the entry fits two sections, pick the one where someone would look for it first, and do not duplicate.
6. **Field notes are curated.** The field notes section is intentionally opinionated and link free. Proposals are welcome as an issue with the reasoning, not as a pull request adding a link.

## Removing things

Removal pull requests are as welcome as additions. If a project is abandoned, a link has rotted, or an entry turned out to be wrong in practice, say so in the description and delete it.

## License

By contributing you agree that your contributions are released under CC0, the same terms as the rest of the list.
