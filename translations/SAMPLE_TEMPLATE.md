# Sample Translation Template

This is a template file showing the structure for translation files.

## Dialog Example

```
# Original English
DIALOG_001=Welcome to the world of Pokemon!
DIALOG_002=My name is Professor Oak.
DIALOG_003=This world is inhabited by creatures called Pokemon!

# Your Translation
DIALOG_001=[Your translation here]
DIALOG_002=[Your translation here]
DIALOG_003=[Your translation here]
```

## UI Text Example

```
# Original English
UI_START_GAME=Start Game
UI_CONTINUE=Continue
UI_OPTIONS=Options
UI_EXIT=Exit

# Your Translation
UI_START_GAME=[Your translation here]
UI_CONTINUE=[Your translation here]
UI_OPTIONS=[Your translation here]
UI_EXIT=[Your translation here]
```

## Pokemon Descriptions Example

```
# Original English
POKEMON_001_NAME=Bulbasaur
POKEMON_001_DESC=A strange seed was planted on its back at birth. The plant sprouts and grows with this Pokemon.

# Your Translation
POKEMON_001_NAME=[Keep official name or translate]
POKEMON_001_DESC=[Your translation here]
```

## Battle Text Example

```
# Original English
BATTLE_USE_ITEM={PLAYER} used {ITEM}!
BATTLE_SUPER_EFFECTIVE=It's super effective!
BATTLE_NOT_VERY_EFFECTIVE=It's not very effective...

# Your Translation
BATTLE_USE_ITEM=[Your translation - preserve {PLAYER} and {ITEM}]
BATTLE_SUPER_EFFECTIVE=[Your translation here]
BATTLE_NOT_VERY_EFFECTIVE=[Your translation here]
```

## Important Notes

1. **Variables**: Keep variable names like {PLAYER}, {POKEMON}, {ITEM} unchanged
2. **Formatting**: Preserve special characters like \n for newlines
3. **Character Limits**: Be aware of text box size constraints
4. **Consistency**: Use the same translation for repeated terms

## Translation Tips

- Research official Pokemon terminology in your language
- Test translations in-game when possible
- Keep a glossary of your translation choices
- Maintain the tone and style of the original
- Ask for help if unsure about context

---

Replace this file with your actual translation files. Common file types:
- `.txt` - Plain text files
- `.json` - JSON format
- `.rb` - Ruby script files (for RPG Maker)
- `.ini` - Configuration files
