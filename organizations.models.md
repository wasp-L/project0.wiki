### Organizations App - Models

Models of organizations app.


***

# Organization
**Organization()**

Table: organizations_organization

Important info on delete: This table is refered from [Organizations_Ranks](https://github.com/wasp-L/project0/wiki/organizations.models#ranks) and it has on_delete=models.CASCADE **BUT** this table is refered from [Character_rel_organization](https://github.com/wasp-L/project0/wiki/characters.models#rel_organization) and it has on_delete=models.PROTECT, so if you wanna delete one record here, delete first the characters_rel_organization.



`    server = models.ForeignKey(Server, on_delete=models.SET_NULL, null=True)`

    `spectrum_id = models.CharField(max_length=10, blank=False, default="")`

    `created = models.DateTimeField(null=False, auto_now_add=True)`
    `modified =models.DateTimeField(null=False, auto_now=True)`

    `name = models.CharField(max_length=50, blank=True)`
    `title = models.PositiveSmallIntegerField(default=0)`
    `avatar_url = models.CharField(max_length=120, blank=True)`

    `status = models.PositiveSmallIntegerField(default=0)`
    `public_status = models.PositiveSmallIntegerField(default=0)`

    `affiliates_allowed = models.BooleanField(default=True)`

    `discord_server = models.CharField(max_length=8, blank=True)`

    `karma = models.SmallIntegerField(default=0)`
    `negative_karma = models.PositiveSmallIntegerField(default=0)`
    `public_karma = models.PositiveSmallIntegerField(default=0)`




***


# Ranks
**Ranks()**

Table: organizations_ranks

`    organization = models.ForeignKey(Organization, on_delete=models.CASCADE)`

    `name = models.CharField(max_length=25, blank=True)`
    `rank = models.PositiveSmallIntegerField(default=0)`
