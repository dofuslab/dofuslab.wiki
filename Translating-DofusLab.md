# Translating DofusLab
## Files that need translating
```
server/app/translations/*/LC_MESSAGES/messages.po
server/app/database/data/items.json (needs translations for Ebony Dofus, Ivory Dofus, Sparkling Silver Dofus, Domakuro, and Prysmaradites)
server/app/database/data/rhineetles.json
server/app/database/data/spells.json (needs translations for conditionalEffects)

client/public/static/locales/*/*.json (ALL_NAMESPACES_DO_NOT_USE is not needed)
```

## Updating models
Use the following scripts to update items and spells with new translations:
```
server/oneoff/sync_item.py
server/oneoff/sync_spell.py
```

You can use `server/oneoff/get_all_spells_with_conditions.py` to update only the spells with conditions.

## Activating language
Files that need to be changed to activate a language
```
client/i18n.ts
server/app/__init__.py
```