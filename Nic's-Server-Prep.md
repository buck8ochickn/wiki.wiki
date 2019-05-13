1. locate your linux distro and install it on a vm
2. then in no particular order.
*  install the ansible package 
*  install the package NetworkManager-tui
*  add none root user to wheel
     ` usermod -aG wheel {username}`
*  ssh-copy-id -i {path to id_rsa} {host}
ss