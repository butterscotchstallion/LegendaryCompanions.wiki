Legendary Companions aims to make the integration process as painless as possible, and using automation wherever possible

## Steps
1. Clone this repository
2. Add your characters, pages, and books to `merged.lsf.lsx`
3. Add your pages and book to `LC_Books.txt`, following the existing patterns
4. Add equipment for each of your companions to `Equipment.txt`
5. Add your page combination to `ItemCombos.txt`
6. Add your summon spells to `LC_Summons.txt`
7. (Optional) If you want unique buffs for your companions, add them to `LC_Summons_Buffs.txt`. Otherwise, use existing spells. *Note:* because these companions are automated, they are unable to cast spells which require manual targeting. You can see examples of how I turned targeted spells into AOE spells usable by automated companions
8. Edit `Integrations.lua` and add your integration to the table. See the example below for a minimal configuration
```lua
LC['integrations'].insert({
    ['Githzerai'] = {
        ['books'] = {
            {
                ['summonMessage']   = 'The book glows with power and opens a portal!',
                ['summonSpells']    = {
                    {
                        ['name']       = 'LC_Summon_Githzerai_Legendary',
                        ['entityUUID'] = GTY_LEGENDARY_UUID
                    },
                },
                ['entityUUIDs']     = {
                    GTY_LEGENDARY_UUID,
                },
                ['name']            = 'BOOK_LC_Githzerai_Combined_Tome_3',
                ['pages']           = {
                    'BOOK_LC_Githzerai_TornPage_01',
                    'BOOK_LC_Githzerai_TornPage_02'
                },
                ['buffPartySpells'] = {
                    'Target_Bless_3_AI',
                },
                ['selfStatus']      = {
                    'WARMAGIC_GITHYANKI',
                }
            }
        }
    }
})
```
9. Rebuild your local copy of Legendary Companions and deploy for testing. You are responsible for making sure your contribution works, but feel free to ask questions if you need help!

