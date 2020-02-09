This is a placeholder until I tidy this up

Box specs: todo

Services used - xmpp and git, znc(?) commented out

had to update the letsencrypt api url to acmev2

Ansible 2.10 - update all state=installed to state=present in all playbooks

Rename all occurrences of tomcat7 to tomcat9 but leave user and group as tomcat

Php 7.2

No longer has  mcrypt so needs to manually compiled and added to php.ini

Need to add php-mbstring
Php-zip
Php sqlite is now php-sqlite3 (check all names and all added extensions)

Make a swap file 1024 MB - composer could not allocate memory

If using ssh specify —-private-key when running playbook or add it to ansible inventory file.

Sudo su to get root on lightsail


Edit authorised keys for deploy user (copy contents of the ubuntu user’s authorised_keys file)

E.g. command to go here.




