# Troubleshooting public keys for github:

### If you try the github tutorial (https://github.com/PennBBL/tutorials/wiki/BBL-Github-Flash-Intro) and get the following error then follow these troubleshooting steps.

Initialized empty Git repository in /home/{USERNAME}/tutorials/.git/

Permission denied (publickey).

fatal: The remote end hung up unexpectedly

### 1. Logon to chead:

ssh {USERNAME}@chead.uphs.upenn.edu

### 2. Get more details to help debug:

ssh -vT git@github.com

### 3. You will see something like this:

OpenSSH_5.3p1, OpenSSL 1.0.1e-fips 11 Feb 2013

debug1: Reading configuration data /etc/ssh/ssh_config

debug1: Applying options for *

debug1: Connecting to github.com [192.30.253.113] port 22.

debug1: Connection established.

debug1: identity file /home/{USERNAME}/.ssh/identity type -1

debug1: identity file /home/{USERNAME}/.ssh/identity-cert type -1

debug1: identity file /home/{USERNAME}/.ssh/id_rsa type -1

debug1: identity file /home/{USERNAME}/.ssh/id_rsa-cert type -1

debug1: identity file /home/{USERNAME}/.ssh/id_dsa type -1

debug1: identity file /home/{USERNAME}/.ssh/id_dsa-cert type -1

debug1: identity file /home/{USERNAME}/.ssh/id_ecdsa type -1

debug1: identity file /home/{USERNAME}/.ssh/id_ecdsa-cert type -1

debug1: Remote protocol version 2.0, remote software version libssh_0.7.0

debug1: no match: libssh_0.7.0

debug1: Enabling compatibility mode for protocol 2.0

debug1: Local version string SSH-2.0-OpenSSH_5.3

debug1: SSH2_MSG_KEXINIT sent

debug1: SSH2_MSG_KEXINIT received

debug1: kex: server->client aes128-ctr hmac-sha1 none

debug1: kex: client->server aes128-ctr hmac-sha1 none

debug1: SSH2_MSG_KEX_DH_GEX_REQUEST(1024<2048<8192) sent

debug1: expecting SSH2_MSG_KEX_DH_GEX_GROUP

debug1: SSH2_MSG_KEX_DH_GEX_INIT sent

debug1: expecting SSH2_MSG_KEX_DH_GEX_REPLY

debug1: Host 'github.com' is known and matches the RSA host key.

debug1: Found key in /home/{USERNAME}/.ssh/known_hosts:5

debug1: ssh_rsa_verify: signature correct

debug1: SSH2_MSG_NEWKEYS sent

debug1: expecting SSH2_MSG_NEWKEYS

debug1: SSH2_MSG_NEWKEYS received

debug1: SSH2_MSG_SERVICE_REQUEST sent

debug1: SSH2_MSG_SERVICE_ACCEPT received

debug1: Authentications that can continue: publickey

debug1: Next authentication method: publickey

debug1: Trying private key: /home/{USERNAME}/.ssh/identity

debug1: Trying private key: /home/{USERNAME}/.ssh/id_rsa

debug1: Trying private key: /home/{USERNAME}/.ssh/id_dsa

debug1: Trying private key: /home/{USERNAME}/.ssh/id_ecdsa

debug1: No more authentication methods to try.

Permission denied (publickey).

### 4. We do not have any keys for SSH to use. The key pieces of information from the above output are: 

1) "-1" at the end of the "identity file" lines which means SSH couldn't find a file to use

2) the "Trying private key" lines which indicate that no file was found. 

If an appropriate key file existed, "identity file" would end with "1" and instead of "Trying private key", it would say "Offering public key"

### 5. Verify that you have a private key generated and loaded into SSH. 

#### #start the ssh-agent in the background

eval "$(ssh-agent -s)"

ssh-add -l

### 6. Agent has no identities

If ssh-add -l returns "The agent has no identities" it means that keys used by ssh (stored in files such as ~/.ssh/id_rsa, ~/.ssh/id_dsa, etc) are either missing, they are not known to the authentication agent (ssh-agent), or their permissions are set incorrectly.

By default, the filenames of the public keys are one of the following:

id_dsa.pub

id_ecdsa.pub

id_ed25519.pub

id_rsa.pub

### 7. Generate a new ssh key

#### #Create a new ssh key, using the provided email as a label.

ssh-keygen -t rsa -b 4096 -C "{YOUREMAIL@example.com}"

#### #When prompted to "Enter a file in which to save the key," press Enter. This accepts the default file location.

#### #At the second prompt, type a secure passphrase.

#### #If it worked, you will get this output:

Your identification has been saved in /home/{USERNAME}/.ssh/id_rsa.

Your public key has been saved in /home/{USERNAME}/.ssh/id_rsa.pub.

The key fingerprint is: {LONG LIST OF LETTERS/NUMBERS} {USERNAME}@pennmedicine.uphs.upenn.edu

The key's randomart image is:

### 8. Next, add your SSH key to the ssh-agent

#### #Start the ssh-agent in the background.

eval "$(ssh-agent -s)"

#### #If you're using macOS Sierra 10.12.2 or later, you will need to modify your ~/.ssh/config file to automatically load keys into the ssh-agent and store passphrases in your keychain (see https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/ for more details).

#### #Add your SSH private key to the ssh-agent 

ssh-add ~/.ssh/id_rsa

#### #Enter passphrase when prompted.

### 9. Check that it worked

ssh-add -l

#### #This should return your key (long list of letters/numbers)

### 10. Finally, add the SSH key to your GitHub account.

#### #Copy the SSH key to your clipboard: 

Locate the hidden .ssh folder (ls -a), open the file in your favorite text editor, and copy it to your clipboard.

If cd /.ssh returns "No such file or directory," use chmod u+x .ssh/

#### #In the upper-right corner of any github page, click your profile photo, then click Settings.

In the user settings sidebar, click SSH and GPG keys.

Click New SSH key or Add SSH key.

In the "Title" field, add a descriptive label for the new key. For example, if you're using a personal Mac, you might call this key "Personal MacBook Air".

Paste your key into the "Key" field.

Click Add SSH key.

### 11. Retry the tutorial command

cd && git clone git@github.com:PennBBL/tutorials.git

#### #Now it should work!

Initialized empty Git repository in /home/{USERNAME}/tutorials/.git/

remote: Counting objects: 61, done.

remote: Total 61 (delta 0), reused 0 (delta 0), pack-reused 61

Receiving objects: 100% (61/61), 15.24 MiB | 6.72 MiB/s, done.

Resolving deltas: 100% (14/14), done.



## For additional troubleshooting, see:

https://help.github.com/articles/error-permission-denied-publickey/

https://help.github.com/articles/checking-for-existing-ssh-keys/

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/