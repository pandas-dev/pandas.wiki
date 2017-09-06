Wes purchased a dedicated machine for running the benchmarks. Ask him or Tom for SSH access if needed.
The results are published to http://pandas.pydata.org/speed/pandas/

## Configuration

The machine can be configured with the [Ansible](http://docs.ansible.com/ansible/latest/index.html) playbook in [this repository](https://github.com/tomaugspurger/asv-runner).

## Publishing

The results are published to another Github repository, https://github.com/tomaugspurger/asv-collection. Finally, we have a cron job on our docs server to pull from https://github.com/tomaugspurger/asv-collection, to serve them from `/speed`. Ask Tom or Joris for access to the webserver.

## Debugging

The benchmarks are scheduled by Airflow. It has a dashboard for viewing and debugging the results. You'll need to setup an SSH tunnel to view them

    ssh -L 8080:localhost:8080 pandas@panda.likescandy.com
