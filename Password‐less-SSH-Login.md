# Generating Keys (Client Side)
You want to generate your keypair from your client machine and then copy your public key to the server you intend on connecting to. \
<img width="647" height="385" alt="image" src="https://github.com/user-attachments/assets/b473fabc-31b2-4c90-9954-32b907cbf16d" /> \
As you can see, we use the command `ssh-keygen` to generate our keypair, select a destination directory and name, and set a password. Now we need to move our public key over to the server. There are a few methods to do this:
## ssh-copy-id
ssh-copy-id works well if you're copying over to a machine that has a password enabled user, as you will need to use a password to initially authenticate.
```
ssh-copy-id -i <directory to public key> <username>@<remote_host>
```

## scp Copy
If you don't have a password authentication enabled user available, you can temporarily create one and send the key to that account via scp.
```
scp <path to public key> <username>@<remote_host>:<remote host directory>
```
Once you have copied the key over, then you can use that account to copy the key to the password-less account.

# Adding Public Key (Server/Host Side)
Now that we have our public key from the client, we need to copy it to our authorized hosts file.
```
echo public_key >> ~/.ssh/authorized_keys
```
## Edit SSH Config File
We also need to make some changes to the SSH config file to globally disable password authentication. While you're here it's also a good idea to make sure remote root login is disabled. Open `/etc/ssh/sshd_config`, uncomment `PasswordAuthentication`, and change the value to `no` \
<img width="448" height="47" alt="image" src="https://github.com/user-attachments/assets/454f1aa1-9d2e-4fee-a096-bc11033c5319" /> \
Also disable root login: \
<img width="144" height="76" alt="image" src="https://github.com/user-attachments/assets/c9e90ab4-f54e-4aad-b67a-0db5d81b3595" /> \
If you're having issues with your keys not being recognized you can also uncomment the following line to point sshd at your key directory: \
<img width="504" height="38" alt="image" src="https://github.com/user-attachments/assets/1aff78ae-9908-47e0-918e-5fef139a29fb" /> \
Don't forget to restart sshd!!