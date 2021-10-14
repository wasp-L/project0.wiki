### Users App - Models

This is a folder called /models/

Models are in **relations.py** and **users.py**


***


### Relations.py

Users app models to declare relation tables


***


# RelUserUnclaimedChar
**RelUserUnclaimedChar()**

Table: users_reluserunclaimedchar

`    user = models.ForeignKey(CustomUser, on_delete=models.CASCADE)`
    `handle = models.CharField(max_length=20)`
    `rel_type = models.PositiveSmallIntegerField(default=0)`
    `steps = models.PositiveSmallIntegerField(default=0)`
    `created = models.DateTimeField(null=False, auto_now_add=True)`



***

# RelUserUser
**RelUserUser()**

Table: users_reluseruser

`    user_1 = models.ForeignKey(CustomUser, on_delete=models.CASCADE, related_name='user_1')`
    `user_2 = models.ForeignKey(CustomUser, on_delete=models.CASCADE, related_name='user_2')`
    `rel_type = models.PositiveSmallIntegerField(default=0)`
    `steps = models.PositiveSmallIntegerField(default=0)`
    `created = models.DateTimeField(null=False, auto_now_add=True)`


***

### Users.py

Users app models to declare custom users models
