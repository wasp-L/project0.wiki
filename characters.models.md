## Models of characters



# Character
**Model Character**

Table: characters_character

This model has special manager [CharacterManager](https://github.com/wasp-L/project0/wiki/characters.managers) with custom update_or_create method [update_or_create_verified()](https://github.com/wasp-L/project0/wiki/characters.managers#update_or_create_verified) to verify the authenticity of the update if it has to update.


Many-to-many: [Organizations_organization](https://github.com/wasp-L/project0/wiki/organizations.models#organization) with rel table: [characters_rel_organization](https://github.com/wasp-L/project0/wiki/characters.models#rel_organization)


`     user = models.ForeignKey(CustomUser, on_delete=models.SET_NULL, null=True)
    server = models.ForeignKey(Server, on_delete=models.SET_NULL, null=True)
    organizations = models.ManyToManyField(
        Organization,
        through='Rel_Organization',
        through_fields=('character', 'organization'),
        related_name = "organization_list")
 
    created = models.DateTimeField(null=False, auto_now_add=True)
    modified =models.DateTimeField(null=False, auto_now=True)

    handle = models.CharField(max_length=20)
    cmoniker = models.CharField(max_length=30, default="Citizen")
    title = models.PositiveSmallIntegerField(default=0)
    avatar_url = models.CharField(max_length=120, blank=True)

    birth = models.DateTimeField(null=False, auto_now_add=True)
    clones_remaining = models.SmallIntegerField(null=False, default=3)

    status = models.PositiveSmallIntegerField(default=0)
    public_status = models.PositiveSmallIntegerField(default=0)

    discord_tag = models.CharField(max_length=32, blank=True)

    # spectrum_id can be Null if char has n/a uee_id or conversion failed
    spectrum_id = models.PositiveIntegerField(default=0, null=True) 
    # spectrum_enlisted can be Null if conversion failed
    spectrum_enlisted = models.DateField(null=True, blank=True)
    spectrum_location = models.CharField(max_length=60, default='Stanton')

    public_karma = models.PositiveSmallIntegerField(default=0)`




***


# RelOrganization
**RelOrganization()**

Table: characters_relorganization

This table should chante (10/14/2021)..

This table add some information to the relation between character and organization.

rank : Its an 0 to 5 integer.

cevent_reputation_allowed : Its boolean, if true, the character can create events with this organization reputation awards.

membership : Its boolean, if true, character is member, if false, character is affiliate.

`    character = models.ForeignKey(Character, on_delete=models.CASCADE)`
    `organization = models.ForeignKey(Organization, on_delete=models.CASCADE)`
    `cevent_reputation_allowed = models.BooleanField(default=True)`
    `rank = models.PositiveSmallIntegerField(default=0)`
    `membership = models.BooleanField(default=True)`