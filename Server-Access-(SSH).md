Server access is gained via SSH, using a .pem file provided by a developer on the project.

To connect to the MetPetDB.com server SSH:

1. Move .pem file (metpetdb_security.pem) to your ssh keys directory.

`cp metpetdb_security.pem ~/.ssh/metpetdb_security.pem`

2. SSH in.

It's important that you sign into the server with the username for what you want to access.  The main deployment is on the username `metpet`, the test deployment is on the username `test`, and the wiki is on the username `wiki`.

`ssh -i ~/.ssh/metpetdb_security.pem **username**@metpetdb.com`