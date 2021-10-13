## Managers

Characters app managers

# CharacterManager

Custom manager for [Character](https://github.com/wasp-L/project0/wiki/character.models#character) model.


***


# update_or_create_verified
**update_or_create_verified(**self, data**)**


            The point of this override function is to prevent if one player with X score
            or publickarma change his handle to other character existing handle and then
            claim this character with other account for example and move his X score or
            public_karma.

            Function:
            - If handle does not exists in characters table > Create.
            - If handle exists, check enlisted and citizen id
            -- enlisted always have to match.
            -- citizen id could not match:
            --- If original id is null and new one is an int > Ok
            --- If original id is a number and new one is different number or null > Fail

            Return: 
            - boolean:
            -- If creating: True: Created ok / False:error 
            -- If updating: False: Failed verify > No actions
            - object Character (created or updated) 
            - boolean: True (created) / False (updated) >> 

            Examples:
                [True, Character, True]
                [True, Character, False]
                [False, Error, False]
                [False, Error, True]