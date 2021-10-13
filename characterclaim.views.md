> 
***

**claim_request_view(request)**

Main character handle view.
- Ask for handle > _char-claim/ask-handle.html_
- Show error if happens > _char-claim/ask-handle.html_
- If POST > Generate claim code and show it to user > _char-claim/claim-code.html_

***


- If request != 'POST' ask handle to user > render _char-claim/ask-handle.html_

- If request.method == 'POST' continue + If form is valid continue

   * Take handle from POST and web content > [get_web_content()](https://github.com/wasp-L/project0/wiki/characterclaim.services#get_web_content)

   * Check if character exists > [check_character()](https://github.com/wasp-L/project0/wiki/characterclaim.services#check_character)

   * If character doesnt exists set error message on context and render > _char-claim/ask-handle.html_

   * If character exist generate code > [generate_claim_code()](https://github.com/wasp-L/project0/wiki/characterclaim.services#generate_claim_code)

   * And render > _char-claim/claim-code.html_


