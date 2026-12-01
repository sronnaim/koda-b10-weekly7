FROM ubuntu:resolute

# installing openssh-server
RUN apt-get update && apt-get install openssh-server -y

# creating user with password
ARG name=yusron

RUN useradd -ms /bin/bash ${name}

# creating user ssh directory, ssh reads this when trying to log in as user
ARG home=/home/${name}
RUN mkdir -m 0700 ${home}/.ssh \
 && chown ${name}:${name} ${home}/.ssh

# copying up default keys
COPY --chown=${name}:${name} --chmod=0600 ./keys/mykey.pub ${home}/.ssh/authorized_keys

# setting up login rules
COPY ./00-hardening.conf /etc/ssh/sshd_config.d/00-hardening.conf
RUN sed -i "s/__USER__/${name}/" /etc/ssh/sshd_config.d/00-hardening.conf

RUN mkdir -pm 0755 /run/sshd

# running sshd in foreground
CMD ["/usr/sbin/sshd", "-D"]