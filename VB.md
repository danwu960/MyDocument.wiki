#sharedfolder, on the host terminal
- VBoxManage sharedfolder add "VM name" --name sharename --hostpath "~/test"

#on the VM terminal
- mkdir /home/<user>/vboxshare
- sudo mount -t vboxsf <thesharedfoldername> /home/<user>/vboxshare 

#reference
- https://askubuntu.com/questions/161759/how-to-access-a-shared-folder-in-virtualbox

#change the storage size
- go to the place of the vb storge file e.g. ~/'VirtualBox VMs'/vm-name/**.vdi
- VBoxManage modifyhd ubuntu18.vdi --resize 30000[size wished]
