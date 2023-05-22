# Installing Docker on pi

# Developing using Docker on raspberry pi #
__on a fresh raspbian lite install__
* install git `sudo apt-get install git`
* install docker `curl -fsSL https://get.docker.com -o get-docker.sh` and then `sudo sh get-docker.sh`
* allow current user to run containers `sudo usermod -aG docker [user_name]`
* ensure you have setup ssh key for git https://docs.github.com/en/authentication/connecting-to-github-with-ssh
* clone repo `git clone git@github.com:jblance/mpp-solar.git`
* ...