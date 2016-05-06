# Development repo setup

We're assuming that you've gotten your public key added to ``~git/.ssh/authorized_keys`` on the server. Note that it's a good idea to create a new keypair for use with this server.

```bash
git clone git@github.com:WhiteHatCP/thewhitehat.club.git
cd thewhitehat.club
git remote add production git@thewhitehat.club:thewhitehat.club
```

To deploy the site, just run ``git push production``, and the server will handle it from there.