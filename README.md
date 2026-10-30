# Reflection

1. The User model hides the password in 2 ways. It does not load it by default, and it removes it before sending a response.

2. Without the limit, a request could ask for too many records. The server could slow down. The person making the request would notice first.

3. I would have to check that the user owns the record before changing or deleting it, and add it in the tower controller. I would also need to require a login for deleting something too.

