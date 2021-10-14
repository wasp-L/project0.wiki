### Global App - Models

...



# InfoContent
**InfoContent()**

class InfoContent(models.Model):
    """ Information content in multiple languages."""

    title = models.CharField(max_length=50, blank=True)
    description = models.TextField(blank=True)
    language= models.CharField(max_length=5, blank=True)