Legendary Companions aims to make the integration process as painless as possible, and using automation wherever possible

## Steps
1. Clone this repository into your mod workspace. See also: [How to create a Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
2. Add your characters, pages, and books to `merged.lsf.lsx`
3. Add your pages and book to `LC_Books.txt`, following the existing patterns
4. Add equipment for each of your companions to `Equipment.txt`
5. Add your page combination to `ItemCombos.txt`
6. Add your summon spells to `LC_Summons.txt`
7. (Optional) If you want unique buffs for your companions, add them to `LC_Summons_Buffs.txt`. Otherwise, use existing spells. *Note:* because these companions are automated, they are unable to cast spells which require manual targeting. You can see examples of how I turned targeted spells into AOE spells usable by automated companions
8. Edit `Integrations.lua` and add your integration to the table. See the example below for a minimal configuration
```lua
LC['integrationManager'].AddIntegration({
    ['name']  = 'FollowersOfZerthimon',
    -- A list of lore books
    ['books'] = {
        {
            -- Name of this book item from the root template
            ['name']            = 'BOOK_LC_Githzerai_Combined_Tome_3',
            -- Names of the pages that when combined create the above book
            ['pages']           = {
                'BOOK_LC_Githzerai_TornPage_01',
                'BOOK_LC_Githzerai_TornPage_02',
            },
            -- This message appears as a message box to inform the user what is going on
            ['summonMessage']   = DEFAULT_SUMMON_MESAGE,
            -- Upon combination of the pages, one of these summoning spells will be cast randomly
            -- to summon your companion
            ['summonSpells']    = {
                {
                    -- Name of the summoning spell in LC_Summons.txt
                    ['name']       = 'LC_Summon_Githzerai_Legendary',
                    -- This should match the UUID of the character
                    ['entityUUID'] = '4973f064-fe29-4857-89fb-a18af7a5d02a',
                    -- This determines the power level and lifetime of the summoned
                    -- companion
                    ['rarity']     = RARITY_LEGENDARY,
                },
            },
            -- When your companion is summoned, it will cast one of these spells on the party
            ['buffPartySpells'] = {
                'Target_Bless_3_AI',
            },
            -- When your companion is summoned, one of these statuses will be applied to the companion
            ['selfStatus']      = {
                'WARMAGIC_GITHYANKI',
            }
        }
    }
})
```
9. Add your Torn Pages to treasure tables throughout the world, wherever makes the most sense for your lore. [Check out this spreadsheet to find Treasure Tables](https://docs.google.com/spreadsheets/d/1rywYHTKG51CGMYOygXjRMz96Nzi_CnffbLvsNpE8b2I/edit?usp=sharing) *Note:* if you add new items to a trader NPC, you must Long Rest before they refresh their inventory
10. Rebuild your local copy of Legendary Companions and deploy for testing. You are responsible for making sure your contribution works, but feel free to ask questions if you need help!
11. Once you're satisfied, open a Pull Request to add your integration!

