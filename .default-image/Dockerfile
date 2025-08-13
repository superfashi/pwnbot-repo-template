FROM docker.io/pwntools/pwntools:stable

# never update
RUN printf "[update]\ninterval=never\n" | sudo tee -a /etc/pwn.conf
WORKDIR /exploit
