# Server repo setup

We're assuming the git user has [[already been set up|Server Configuration#set-up-the-git-user]].

While logged in as git, we need to create our repo:

```bash
mkdir ~/thewhitehat.club
cd ~/thewhitehat.club
git init .
git config receive.denyCurrentBranch false
touch .git/hooks/post-receive && chmod 775 .git/hooks/post-receive
```

Now we need to write the ``post-receive`` hook. This script will be run whenever someone pushes to the repo. This just updates the local copy of the source (the files in ``~/thewhitehat.club``) to the most recent commit in master, and runs the build.

For the moment, our build process just copies the files to ``/var/www``, and compresses those files. Nginx will usually gzip our HTML/CSS files on the fly, but if we generate our own .gz files (with zopfli) then we can save it the work.

``.git/hooks/post-receive``:

```sh
#!/bin/sh
cd ..
GIT_DIR=.git git checkout -f
rsync -a --exclude=.git ./* /var/www/thewhitehat.club/
find /var/www/thewhitehat.club/ -name "*.css" -o -name "*.html" | xargs zopfli -v --i1000 $1
```

# Development repo setup

We're assuming that you've gotten your public key added to ``~git/.ssh/authorized_keys`` on the server. Note that it's a good idea to create a new keypair for use with this server.

```bash
git clone git@github.com:WhiteHatCP/thewhitehat.club.git
cd thewhitehat.club
git remote add production git@thewhitehat.club:thewhitehat.club
```

To deploy the site, just run ``git push production``, and the server will handle it from there.