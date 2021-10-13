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


**get_web_content(**url**)**

Use the function urllib.request.urlopen(url) to get the web_content of url, decode it to UTF-8 and return the str()


***



**get_data_from_string(**web_content, clave_string, initial_position, final_position, final_string**)**

This function, get the position of string clave_string inside web_content.

Then take a substring from this position plus initial_position until this position plus final_position or it meets final_string.

For example:

web_content = "abcdefghijk"
clave_string = "de"
initial_position = 1
final_position = 5
final_string = "h"

"efg" = get_data_from_string(web_content,clave_string,initial_position, final_position, final_string)



***


