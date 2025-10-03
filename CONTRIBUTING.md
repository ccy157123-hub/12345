# Contributing to Pokemon Fangames Translation Project

Thank you for your interest in contributing to this project! This document provides guidelines for contributing translations and documentation.

## How to Contribute

### Types of Contributions

We welcome several types of contributions:
1. **Translations** - New or improved translations for supported games
2. **Documentation** - Guides, tutorials, and helpful resources
3. **Tools** - Scripts or tools to help with translation process
4. **Bug Reports** - Issues with existing translations or documentation
5. **Game Support** - Adding support for new fangames

## Getting Started

### Prerequisites

Before contributing, please:
1. Read the [Translation Guide](TRANSLATION_GUIDE.md)
2. Check if translation for your language already exists
3. Verify the game is appropriate for this project
4. Ensure you have rights to share your translation

### Setting Up

1. **Fork the Repository**
   - Click the "Fork" button on GitHub
   - Clone your fork locally

2. **Create a Branch**
   ```bash
   git checkout -b translation/game-name-language-code
   ```
   Example: `translation/infinite-fusion-german`

3. **Make Your Changes**
   - Add translation files in the appropriate directory
   - Update relevant README files
   - Follow the project structure

## Contribution Guidelines

### Translation Contributions

#### File Organization

Place your translations in the correct directory:
```
/translations
  /[game-name]
    /[language-code]
      /[your-translation-files]
      README.md
```

Example:
```
/translations
  /pokemon-infinite-fusion
    /de
      /dialog
      /ui
      README.md
```

#### Required Files

When submitting a translation, include:

1. **Translation Files** - The actual translated content
2. **README.md** - Documentation for your translation including:
   - Translation status (what's complete)
   - How to use the translation
   - Any known issues
   - Credits for contributors
3. **translation_notes.md** (optional) - Notes about translation decisions

#### Translation Quality

Please ensure:
- [ ] Translations are accurate and contextually appropriate
- [ ] Consistent terminology throughout
- [ ] Proper grammar and spelling
- [ ] Text fits within game constraints (character limits)
- [ ] Tested in-game (if possible)
- [ ] All formatting codes preserved
- [ ] Special characters display correctly

### Documentation Contributions

When contributing documentation:
- Use clear, concise language
- Include examples where helpful
- Keep formatting consistent with existing docs
- Verify all links work
- Ensure technical accuracy

### Code/Tool Contributions

If contributing tools or scripts:
- Include clear documentation
- Add usage examples
- Ensure cross-platform compatibility when possible
- Comment your code
- Test thoroughly

## Submission Process

### Pull Request Guidelines

1. **Prepare Your Submission**
   - Test your changes thoroughly
   - Update all relevant documentation
   - Commit with clear, descriptive messages

2. **Commit Messages**
   Use descriptive commit messages:
   ```
   Good: "Add German translation for Pokemon Infinite Fusion UI"
   Bad: "Update files"
   ```

3. **Create Pull Request**
   - Push your branch to your fork
   - Open a pull request against the main repository
   - Fill out the pull request template
   - Link any related issues

4. **Pull Request Description**
   Include:
   - What game and language
   - What has been translated
   - Translation status/completeness
   - How you tested it
   - Any special notes

### Review Process

After submitting:
1. Maintainers will review your contribution
2. You may receive feedback or requests for changes
3. Make requested changes if needed
4. Once approved, your contribution will be merged

## Translation Standards

### Naming Conventions

- **Folders**: Use lowercase with hyphens (e.g., `pokemon-infinite-fusion`)
- **Language Codes**: Use ISO 639-1 codes (e.g., `en`, `es`, `fr`, `de`)
- **Files**: Use descriptive names (e.g., `dialog.txt`, `ui_text.txt`)

### File Formats

- Use UTF-8 encoding for all text files
- Line endings: LF (Unix-style) preferred
- Include a newline at end of files
- No trailing whitespace

### Documentation

- Use Markdown for documentation files
- Include a README.md in each translation folder
- Keep line length reasonable (80-100 characters when possible)
- Use proper Markdown formatting

## Supported Games

Currently supported fangames:
- Pokemon Infinite Fusion
- Pokemon Reborn
- Other popular fangames (see documentation)

### Adding a New Game

To add support for a new game:

1. **Check if appropriate**
   - Is it a Pokemon fangame?
   - Is it actively played/developed?
   - Is translation legally/ethically acceptable?

2. **Create structure**
   ```
   /translations
     /[new-game-name]
       README.md
       /[language-code]
   ```

3. **Documentation**
   - Add comprehensive README for the game
   - Include translation instructions
   - List tools needed
   - Add resources and links

4. **Submit**
   - Open pull request with new game support
   - Explain why the game should be added
   - Provide initial translation if available

## Code of Conduct

### Our Standards

- Be respectful and inclusive
- Provide constructive feedback
- Accept criticism gracefully
- Focus on what's best for the community
- Show empathy towards others

### Unacceptable Behavior

- Harassment or discriminatory language
- Trolling or insulting comments
- Personal or political attacks
- Publishing others' private information
- Other unprofessional conduct

### Enforcement

Violations may result in:
- Warning
- Temporary ban
- Permanent ban

Report issues to project maintainers.

## Legal Considerations

### Copyright

- Only submit translations you created or have rights to share
- Don't include game files, ROMs, or copyrighted content
- Respect original creators' wishes
- Give proper attribution

### License

By contributing, you agree that your contributions will be licensed under the same license as this project.

### Pokemon Copyright

Pokemon is copyrighted by Nintendo, Game Freak, and The Pokemon Company. This project is for fan purposes only and does not claim ownership of any Pokemon-related trademarks.

## Getting Help

### Questions?

If you need help:
1. Check the [Translation Guide](TRANSLATION_GUIDE.md)
2. Search existing issues
3. Ask in discussions
4. Contact maintainers

### Resources

- [Main README](README.md)
- [Translation Guide](TRANSLATION_GUIDE.md)
- [Project Issues](../../issues)
- [Project Discussions](../../discussions)

## Recognition

Contributors will be:
- Listed in project credits
- Acknowledged in release notes
- Thanked in the community

## Thank You!

Your contributions help make Pokemon fangames accessible to players worldwide. Thank you for being part of this community!

---

For questions about these guidelines, please open an issue or contact the maintainers.
