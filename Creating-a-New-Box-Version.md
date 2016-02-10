1. Clone the repo and checkout the desired branch
2. Make changes to the provisioning scripts, and commit them
3. Run `vagrant up` to create a new VM
4. SSH into the box, and run the following to reduce the size:
    ````
    # Clear up aptitude
    sudo apt-get clean
    # "zero out" the drive (can take a while)
    sudo dd if=/dev/zero of=/EMPTY bs=1M
    sudo rm -f /EMPTY

    # Remove bash history
    cat /dev/null > ~/.bash_history && history -c && exit
    ````