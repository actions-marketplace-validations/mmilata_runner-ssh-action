Run sshd in the job environment for interactive debugging, reachable as a Tor onion service.

### Usage

* Add the action to your job.
  ```yaml
  - uses: mmilata/sshd-onion-action@v1
  ```
  Please note that this [installs Nix](https://github.com/cachix/install-nix-action) if the runner doesn't have it.
* Start the workflow.
* Wait for the onion address to appear in the workflow log.
* Connect from your workstation using the command from previous step and do the debugging. Tor needs to be installed and running.
  ```sh
  # example
  ssh -o ProxyCommand='nc -x localhost:9050 %h %p' runner@h2x7nbgcb3teqn6cih3smrpp6em7ppt25w3lm3gzyukvgc3lrngy4did.onion
  ```
* Stop the SSH server and let the job continue.
  ```sh
  ~/stop-ssh.sh
  ```

### Inputs

| Name      | Required | Description                                                                                        |
| -         | -        | -                                                                                                  |
| `minutes` | No       | How long to keep sshd running. Defaults to 60.                                                     |
| `ssh-key` | No       | SSH pubkey accepted for login. Defaults to the GitHub keys of the user who trigerred the workflow. |
