# Preparation
* Buy a domain name if you do not have one.
* Set the domain name's nameservers to ```ns1.digitalocean.com```, ```ns2.digitalocean.com```, and ```ns3.digitalocean.com```. It may take a while for the DNS to propagate, which is why we do this first.
* Create a new droplet in your DigitalOcean control panel. I use the basic 512 one right now and it seems to work fine. In the hostname field, type in ```mail.DOMAIN.TLD``` where ```DOMAIN.TLD``` is your domain name. This is important as DigitalOcean's reverse DNS system uses this hostname to set it up. Pick whatever region you'd like. For distribution, choose Debian 7.0 x64. Enable VirtIO and if you want, backups, but I recommend getting a Tarsnap account and setting that up with Sovereign instead of using DigitalOcean's backups. Click the big button that says Create Droplet! Wait for the email to be sent with your root password, or if you login with an SSH key then you know the drill.
* Login into your server with the instructions in your email. Change the root password by typing ```passwd```. Now we're going to create a new user for sovereign to work with and set up SSH access for it.

```
useradd deploy
passwd deploy
mkdir /home/deploy
mkdir /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
```

If you don't have a public/private SSH key pair on your connecting computer, [generate one now](https://help.github.com/articles/generating-ssh-keys)

* Once you have your public/private key pair, open up your public key and copy the contents into a file called ```/home/deploy/.ssh/authorized_keys``` on your server with ```nano /home/deploy/.ssh/authorized_keys```. Set the permissions for the file and own your home directory:

```
chmod 400 /home/deploy/.ssh/authorized_keys
chown deploy:deploy /home/deploy -R
```

* Now we need to set up passwordless sudo. On your server, type ```visudo``` and comment out the line that reads ```%sudo   ALL=(ALL:ALL) ALL``` but add a line under ```root    ALL=(ALL:ALL) ALL``` that reads ```deploy  ALL=(ALL) NOPASSWD: ALL```. Press ```Ctrl+O``` then ```Ctrl+X``` and then type ```exit``` to end the SSH session.

* Log back in to SSH, but this time log in with the username deploy. So it would be ```ssh deploy@YOURIP```. If everything was successful, you should have automatically logged in.

* Let's update the server even though sovereign does this for us. There's a kernel upgrade and it's better if we take care of this ourselves before sovereign tries and updates everything. So:
```
sudo apt-get update
sudo apt-get upgrade
sudo init 6
```

Wait a few minutes and SSH back in to make sure the server's booted up. After you've made sure it's on, exit out.