This page is about how to install try_out_noise on a fresh Digital Ocean instance.

### As root user

Create a new user called `noise`:

    adduser --disabled-password noise

Give the `noise` user `sudo` access as you sometimes need root privileges for admin tasks (like starting/stopping Systemd services). Also give permission to read the logs of the processes spawned by Systemd via `journalctl`:

    usermod -aG sudo,systemd-journal noise

Give all the existing admins (that have root access) access to the `noise` user:

    mkdir /home/noise/.ssh
    chmod 700 /home/noise/.ssh
    sudo cp /root/.ssh/authorized_keys /home/noise/.ssh/
    chown -R noise:noise /home/noise/.ssh

`sudo` needs a password by default. But the `noise` user doesn't have one, hence make the `sudo` passwordless for the `noise` user. Add a new file `/etc/sudoers.d/50-noise` with the following contents:

    # Make `sudo` not requiring a password for user `noise` (as it was created
    # with `adduser --disabled-password noise`)
    noise ALL=(ALL) NOPASSWD:ALL

Now the `noise` user should be set up properly. The next steps can be performed as that user.

### As noise

Install Rust so that `node-noise` can be built:

    curl https://sh.rustup.rs -sSf | sh

If you are unsure, just always say "yes".

Install Node:

    curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
    sudo apt-get install -y nodejs

Now clone the actual `try_out_noise` repository and go into that directory:

    git clone https://github.com/pipedown/try_out_noise
    cd try_out_noise

Now follow the `try_out_noise` README.
