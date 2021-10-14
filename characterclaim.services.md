### SERVICES

Services for characterclaim app views.



***

**Local vars**

Url string to get characters in spectrum
> `url_spectrum_characters = "https://robertsspaceindustries.com/citizens/"`


Url string to to apply to spectrum character profile to get organizations
> `path_spectrum_characters_organizations = "/organizations/"`


Url string to get organizations in spectrum
> `url_spectrum_organizations = "https://robertsspaceindustries.com/orgs/"`


Path to acces members web in organizations profile ( url_spectrum_organizations + sid + path)
> `path_spectrum_organizations_members = "/members/"`


***

# get_web_content
**get_web_content(**url**)**

Use the function urllib.request.urlopen(url) to get the web_content of url, decode it to UTF-8 and return the str()


***


# get_data_from_string
**get_data_from_string(**web_content, clave_string, initial_position, final_position, final_string**)**

This function is used to extract specify substring from spectrum website (or other one).

This function, get the position of string _clave_string_ inside _web_content_.

Then take a substring from this position plus _initial_position_ until this position plus _final_position_ or it meets _final_string_.

For example:

`web_content = "abcdefghijk"`
`clave_string = "de"`
`initial_position = 1`
`final_position = 5`
`final_string = "h"`

"**efg**" = get_data_from_string(web_content,clave_string,initial_position, final_position, final_string)



***


# convert_spectrum_id_to_int
**convert_spectrum_id_to_int(**uee_id_str**)**

This function is used to normalize the extracted spectrum data in uee id area to save in database.

_uee_id_str_ can be it can be "_#1234567_" or "_n/a_"

- If it "n/a" return **None**

- If its "#1234567" pop the # and return **integer value**.



***

# convert_spectrum_date_to_date
**convert_spectrum_date_to_date(**spectrum_date_str**)**

This function is used to normalize the extracted spectrum data in enlisted area to datetime object to save it in data base.

It returns **datetime**.
 
 

***
 
# check_character
**check_character(**web_content, handle**)**

This function is used to check if the character exists. 

It needs web_content from the character url and the handle of the character.

Check if handle is inside web_content.
 
 

***

 
# get_claim_data
**get_claim_data(user)** 
 
This function is used to get and return the claim_code record of user in database.

Return claimcode object.
 
 
 

***
 
# delete_claim_code
**delete_claim_code(**user,claim_code**)**
 
This function is used to delete a claim_code record in database when one character is claimed by this user.
 

***
 
# check_claim_code
**check_claim_code(**web_content, claim_code**)**

This function is part of the system to check if the user is real owner of the character.

This function check if claim_code is inside the web_content using [get_data_from_string()](#get_data_from_string) function.

This function returns True if finds claim_code, or False if didnt find.
  
  
***
 

# get_character_profile_data
**get_character_profile_data(**web_content**)**

This function is used to get all the data from the spectrum character profile.

The data is:_cmoniker, spectrum_id, spectrum_enlisted, spectrum_location, avatar_url_

Uses: [get_data_from_string()](#get_data_from_string) [convert_spectrum_id_to_int()](#convert_spectrum_id_to_int) [convert_spectrum_date_to_date()](#convert_spectrum_date_to_date) 

Returns dictionary.

`    spectrum_data = {`
        `'cmoniker': cmoniker,`
        `'spectrum_id': spectrum_id,`
        `'spectrum_enlisted': spectrum_enlisted,`
        `'spectrum_location': spectrum_location,`
        `'avatar_url': avatar_url`
    `}`


***



# get_character_profile_organizations_data
**get_character_profile_organizations_data(**web_content**)**

This function is used to get all the data of main organization from the spectrum character profile.

The data is:_spectrum_id, name, rank_name, rank_level_

Uses: [get_data_from_string()](#get_data_from_string) 

Returns dictionary.

`    spectrum_data = {`
        `'spectrum_id': spectrum_id,`
        `'name' : name,`
        `'rank_name': rank_name,`
        `'rank_level': rank_level`
    `}`



***


# get_organizations
**get_organizations(**web_content**)**

This function is not used yet, and half implemented.

This function get all the organizations inside _web_content_ , it should be the web content from organizations tab of character profile in spectrum.

This function use: [get_data_from_string()](#get_data_from_string) 


***

# generate_claim_code
**generate_claim_code(**user, handle**)**

Generate claim code:
Generate random 4 digits number and prepare string
Check if user has registry in claimcode table
Update registry with new data or create new one
Return string to set in spectrum

Return example: [ XPanel : 0123 ]


***

# get_data_and_crup_character
**get_data_and_crup_character(**user,web_content,handle**)**

This function get data from spectrum character profile (web_content) and update or create in database with verify method.

- Get data using [get_character_profile_data()](#get_character_profile_data)

- Use the custom update_or_create method of [Character](https://github.com/wasp-L/project0/wiki/character.models#character) manager [update_or_create_verified()](https://github.com/wasp-L/project0/wiki/characters.managers#update_or_create_verified) .

Returns: 
`{Boolean, Character or error_str, Boolean}`

1º Boolean: True if success, False if failed (inclusive fail the verify method)

Character object or string with error text

2º Boolean: True if created, False if updated.


***


# get_data_and_crup_organizations
**get_data_and_crup_organizations(**web_content, character**)**

This function is used to get the main organization data in character spectrum profile and create / update the organizations table, the organizations rank table, the organizations_characters table, the character table and delete the record on claim_codes table.

    In the future when implemented the whole affiliateds organizations feature
    this function should modify to loop crup all organizations.

    Meanwhile only works for main organization it set the membership, main and active
    boolean fields default as true always.



- Get the organizations data from spectrum > [get_character_profile_organizations_data()](#get_character_profile_organizations_data)

- Update / Create [organizations_organization](https://github.com/wasp-L/project0/wiki/organizations.models#organization) with update_or_create method

- Update / Create [organizations_ranks](https://github.com/wasp-L/project0/wiki/organizations.models#ranks) with the actual rank name of this char

- Update / Create [character_relorganization](https://github.com/wasp-L/project0/wiki/character.models#RelOrganization) 
  **Note**  This is point is using temporal vars to set membership, main and active as true meanwhile this function only works for main organization.

Return [organizations_organization](https://github.com/wasp-L/project0/wiki/organizations.models#organization) (created/updated) object

