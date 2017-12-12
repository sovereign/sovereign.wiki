Some people had issues with their **selfoss** and **wallabag** credentials. Here's how i managed to edit both via ssh:

### selfoss:
- Visit https://news.example.com/password and generate your hash.
- Afterwards set the `password` in `/var/www/selfoss/config.ini` to the generated hash.

### wallabag:
(instructions found [here](https://github.com/wallabag/wallabag/issues/1092#issuecomment-74593670), added some details)
- Look up your wallabag salt: `cat /var/www/wallabag/inc/poche/config.inc.php`
- Create a SHA1-hash from your **password**, **login** and the **salt**. You can use [this generator](http://www.sha1-online.com/). For instance, `**passwordloginsalt**` gives 1bbc43879ee7fb5c78c8dcefee1f9f31d0ffe4f2. I'll use these credentials in the insert statement below, make sure to use your own ^^ 
- Switch to the postgres user: `su postgres`
- Log into the wallabag db: `psql wallabag`
- With `\d` you'll get all tables. To quit the view type `q`
- My users table was clear, but look it up with: `SELECT * FROM users;`
- If empty, add your user with: INSERT INTO users VALUES (1,'**login**','1bbc43879ee7fb5c78c8dcefee1f9f31d0ffe4f2','**login**','your@mail.adress'); 
- Otherwise change the existing entry accordingly. Be sure to end your sql-statements with ";"
- You don't have to provide your mail adress.
- Type `\q` to quit psql

As it took me second try at a new installation, be shure to replace the 'login's with your credentials in the sha1 generator and the INSERT statement :-)