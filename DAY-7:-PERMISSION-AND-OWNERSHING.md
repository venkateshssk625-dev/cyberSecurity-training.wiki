PRIVILLIGE TO ACCESS THE ONE GROUP:
 1.GROUP
  sudo groupadd groupname: it will created one group name only for one time.
  ex: sudo groupadd black hat
  password: kali
 2) verifying group:
   it means it will verifying the group names.
 ex: cat /etc/ group
 output: developers :x:1002
 3) deleting the user
  sudo deluser groupname: to delete the user inside the group.
  ex: sudo userdel hacker
 4) Adding user to group: 
    sudo usermod -aG groupname username: to adding username to group name in successfully.
  ex: sudo usermod -aG black hat hacker
 5) checking the group membership:
    groups: to checking username and groups
   ex: groups hacker
 output: hacker black hat