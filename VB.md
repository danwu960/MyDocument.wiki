#sharedfolder, on the host terminal
- VBoxManage sharedfolder add "VM name" --name sharename --hostpath "~/test"

#on the VM terminal
- mkdir /home/<user>/vboxshare
- sudo mount -t vboxsf sharename /home/<user>/vboxshare 

#reference
- https://askubuntu.com/questions/161759/how-to-access-a-shared-folder-in-virtualbox
