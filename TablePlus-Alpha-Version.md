## TablePlus Alpha releae.

#### Requirements:

- Ubuntu 64 bit.

#### How to install

```
# Add TablePlus gpg key
wget -O - -q http://deb.tableplus.com/apt.tableplus.com.gpg.key | sudo apt-key add - 

# Add TablePlus repo
sudo add-apt-repository "deb [arch=amd64] https://deb.tableplus.com/debian tableplus main"

# Install
sudo apt update
sudo apt install tableplus
```

Note:
- This is an alpha version with basic features.
- We will release a TablePlus update weekly, and you can update it with the command: 

```
sudo apt update && sudo apt upgrade
```

- It's free without any limitation and it will remain completely until out of beta.
- TablePlus is freemium application maintained by TablePls team.
- Report bug and request feature here: https://github.com/TablePlus/tableplus-linux/issues