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


# Rel_Organization
**Rel_Organization()**

Table: characters_rel_organization

This table is the many-to-many relation table between [Characters_character](https://github.com/wasp-L/project0/wiki/characters.models#character) and [Organizations_organization](https://github.com/wasp-L/project0/wiki/organizations.models#organization) and add some information to the relation between character and organization.

Related tables : [Organizations_Ranks](https://github.com/wasp-L/project0/wiki/organizations.models#ranks)

membership ( Boolean ) : True if its Member, False if its affiliate.

cevent_reputation_allowed (Boolean) : If character is allowed to give reputation of this organization as a reward for custom events to other character.

main ( Boolean) : True to set as a showed organization in XPanel profile

active (Boolean) : True to give reputation from his activities to this organization



`        """ Relations between character and organizations. """

    character = models.ForeignKey(Character, on_delete=models.CASCADE)
    organization = models.ForeignKey(Organization, on_delete=models.CASCADE)
    
    rank = models.ForeignKey(Ranks, on_delete=models.PROTECT)

    # Membership: True = Member / False = Affiliate
    membership = models.BooleanField(default=True)
    # Organization showed in char profile
    main = models.BooleanField(default=False)
    # Organization active for reputation rewards
    active = models.BooleanField(default=False)
    # Allowed to give reputation to others on custom events rewards
    cevent_reputation_allowed = models.BooleanField(default=True)`