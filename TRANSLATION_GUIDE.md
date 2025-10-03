# Translation Guide for Pokemon Fangames

This comprehensive guide will help you translate Pokemon fangames effectively.

## Table of Contents
1. [Getting Started](#getting-started)
2. [Tools and Software](#tools-and-software)
3. [Translation Process](#translation-process)
4. [Best Practices](#best-practices)
5. [Common Issues](#common-issues)
6. [Resources](#resources)

## Getting Started

### Prerequisites
- Basic understanding of the source and target languages
- Familiarity with Pokemon terminology
- Patience and attention to detail
- The game you want to translate (legally obtained)

### Understanding Game Structure

Most Pokemon fangames are built on one of these engines:
- **RPG Maker XP/VX/MV** - Most common for fangames
- **Pokemon Essentials** - Framework built on RPG Maker
- **ROM Hacks** - Modified original Pokemon games

## Tools and Software

### Essential Tools

#### For RPG Maker Games
1. **RPG Maker XP/VX/MV** - Official editor (trial or purchased)
   - Can open and edit game projects directly
   - Access to all scripts and data files

2. **RPG Maker Trans** (Free)
   - Automated extraction and insertion
   - Supports multiple RPG Maker versions
   - Translation memory features

3. **Translator++** (Free/Paid)
   - Visual translation interface
   - Preview translations in context
   - Batch processing capabilities

#### For ROM Hacks
1. **AdvanceMap** - Map editing for GBA ROMs
2. **XSE (eXtreme Script Editor)** - Script editing
3. **NUPS (Nitro Patcher)** - Applying patches
4. **Hex Editor** - Low-level editing (HxD, Hex Workshop)

#### Text Editors
- **Notepad++** - Windows, supports many encodings
- **Visual Studio Code** - Cross-platform, powerful features
- **Sublime Text** - Fast and lightweight
- **Atom** - Hackable text editor

### Optional Tools
- **Translation Memory Software** (OmegaT, Trados)
- **Dictionary Tools** - For consistency
- **Version Control** (Git) - Track changes

## Translation Process

### Step 1: Preparation

1. **Backup Everything**
   ```
   Create a full backup of the game folder before starting
   ```

2. **Identify Text Files**
   - RPG Maker: `Data/Scripts.rxdata`, PBS files
   - ROM Hacks: Text in ROM, script files

3. **Extract Text**
   - Use appropriate tools to extract all translatable text
   - Create a glossary of repeated terms

### Step 2: Translation

1. **Create Glossary**
   - Pokemon names (use official translations)
   - Move names (translate consistently)
   - Ability names
   - Item names
   - Character names (decide whether to translate)
   - Location names

2. **Translate Systematically**
   - Start with UI elements
   - Then system messages
   - Dialog and story text
   - Descriptions (Pokemon, moves, items)
   - Tutorial text

3. **Context is Key**
   - Understand the context before translating
   - Jokes and cultural references may need adaptation
   - Character personalities should remain consistent

### Step 3: Implementation

1. **Insert Translations**
   - Use the same tool to insert translations back
   - Maintain file encoding (usually UTF-8)
   - Preserve special characters and formatting

2. **Compile**
   - For Essentials games: Use debug mode to compile PBS
   - For RPG Maker: Save the project
   - For ROMs: Apply patches with tools

### Step 4: Testing

1. **Initial Test**
   - Launch the game
   - Check for crashes or errors
   - Verify text displays correctly

2. **Comprehensive Testing**
   - Play through translated sections
   - Check text box overflow
   - Verify all menus work correctly
   - Test battle text
   - Check item/Pokemon descriptions

3. **Quality Assurance**
   - Look for typos and grammar errors
   - Check consistency across the game
   - Ensure proper spacing and formatting

## Best Practices

### Translation Quality

1. **Maintain Consistency**
   - Use the same translation for repeated terms
   - Keep a glossary document
   - Reference official Pokemon translations

2. **Respect Character Limits**
   - Dialog boxes have limited space
   - Text must fit without overflow
   - May need to abbreviate or rephrase

3. **Preserve Tone and Style**
   - Match the original's tone (serious, humorous, etc.)
   - Keep character personalities intact
   - Adapt culturally when necessary

4. **Technical Considerations**
   - Don't modify variable names in scripts
   - Preserve formatting codes (\\n, \\c[1], etc.)
   - Keep special characters intact (é, ñ, ü, etc.)

### Pokemon-Specific Guidelines

1. **Pokemon Names**
   - Use official translations when available
   - For fan-made Pokemon, be consistent
   - For fusions, follow established patterns

2. **Move Names**
   - Check official translations first
   - Keep within character limits
   - Maintain the essence of the move

3. **Ability Names**
   - Use official translations
   - For fan-made abilities, translate descriptively

4. **Type Names**
   - Always use official type translations
   - Maintain consistency across all text

### Formatting Codes

Common RPG Maker formatting codes:
- `\\n` - Line break
- `\\c[n]` - Change text color (n = color number)
- `\\v[n]` - Display variable value
- `\\n[n]` - Display actor name
- `\\g` - Display currency symbol

**Important**: Always preserve these codes in your translation!

## Common Issues

### Problem: Text Overflow

**Symptom**: Text doesn't fit in dialog boxes

**Solution**:
- Use shorter synonyms
- Abbreviate when appropriate
- Split into multiple text boxes
- Rephrase the sentence

### Problem: Encoding Issues

**Symptom**: Special characters display as question marks or boxes

**Solution**:
- Ensure file is saved in UTF-8 encoding
- Check if the game's font supports your characters
- May need to replace game font
- Use character set appropriate for the game engine

### Problem: Game Crashes After Translation

**Symptom**: Game won't start or crashes when accessing translated content

**Solution**:
- Check for syntax errors in scripts
- Verify file encoding is correct
- Ensure you didn't modify code, only text strings
- Restore backup and try again

### Problem: Variables Not Displaying

**Symptom**: `\\v[1]` shows literally instead of variable value

**Solution**:
- You may have escaped the backslash
- Use the exact formatting code from original
- Check if there are extra spaces

## Resources

### Official Pokemon Resources
- [Pokemon Official Website](https://www.pokemon.com)
- [Bulbapedia](https://bulbapedia.bulbagarden.net/) - Comprehensive Pokemon wiki
- [Serebii.net](https://serebii.net/) - Pokemon database
- [Pokemon Showdown](https://play.pokemonshowdown.com/) - Has translations in many languages

### Community Resources
- **PokeCommunity** - ROM hacking and fangame community
- **Relic Castle** - Pokemon fangame development
- **Reddit**:
  - r/PokemonROMhacks
  - r/PokemonFangames
- **Discord Servers** - Most fangames have official servers

### Learning Resources
- **Pokemon Essentials Wiki** - For Essentials-based games
- **RPG Maker Forums** - For RPG Maker questions
- **ROM Hacking Tutorial Sites** - For ROM hack translations

### Translation Tools
- [RPG Maker Trans Download](https://www.rpgmakerweb.com/)
- [Translator++ Website](https://dreamsavior.net/translator-the-game-translator/)
- [Pokemon Essentials](https://essentialsdocs.fandom.com/)

## Tips for Success

1. **Start Small** - Translate a small section first to understand the workflow
2. **Join Communities** - Connect with other translators
3. **Document Your Work** - Keep notes on decisions and conventions
4. **Test Frequently** - Don't wait until the end to test
5. **Ask for Help** - Reach out to game developers or community
6. **Be Patient** - Translation takes time; don't rush
7. **Respect Creators** - Always credit original creators
8. **Share Knowledge** - Help other translators with your experience

## Legal and Ethical Considerations

1. **Copyright**
   - Fangames are fan-made and not official
   - Don't distribute game files, only translations
   - Respect cease and desist notices

2. **Creator Wishes**
   - Check if the creator allows translations
   - Credit the original creator
   - Follow any guidelines they've provided

3. **Community**
   - Share your translations with the community
   - Help others who want to translate
   - Contribute back to the projects you enjoy

## Contributing to This Project

If you've created a translation:
1. Fork this repository
2. Add your translation files in the appropriate folder
3. Update the README with your language
4. Submit a pull request

For questions or suggestions about this guide:
- Open an issue in this repository
- Contact the maintainers

---

Happy translating! May your Pokemon adventures be enjoyed in many languages! 🌍
