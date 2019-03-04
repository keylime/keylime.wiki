The following is a guide to mounting your local repository as a Docker volume and performing a test run using a TPM simulator.

This requires a working installation of Docker. See your distributions guide on how to set that up. 

As kick example, on Fedora 29:

    sudo dnf -y install dnf-plugins-core
    sudo dnf install docker-ce docker-ce-cli containerd.io
    sudo usermod -aG docker $USER
    sudo systemctl enable docker
    sudo systemctl start docker

Note: login and out of your shell, if you want to run docker as `$USER`

You can now run the following script:

https://github.com/keylime/python-keylime/blob/master/.ci/run_local.sh

ToDo: 
* update with podman, once I find out why its failing with the hub.docker.io (used by our CI)
* drop into a shell after running (helpful for debugging).




