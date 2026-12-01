# plenty_control

Apply changes generated with `plenty_plan` to your cluster.

## setup

Install all requirements to a new virtual environment:

    python -m venv env
    . env/bin/activate

    # or, if you use fish
    . env/bin/activate.fish

    pip install -e .[dev]

To create a vault file for secrets, initialize a new vault:

    ansible-vault create hosts/group_vars/all/vault.yml

and add the needed config - see `hosts/group_vars/all/vault.yml.dist` for a template. Afterwards, add the vault password to a file called `.vault_pass`.

`plenty-control` needs to have ssh access to all execution points. If you dont have something in place already, generate a new ssh keypair and distribute the public key to your EPs.

## usage

Run `plenty-control` with

    ansible-playbook --inventory hosts/inventory.yaml site.yml


For a more permanent installation, it is recommended to run this tool as a systemd unit. Example unit files can be found in `systemd_units/`.


## condor setup

### schedd

All submitted jobs need to jave a JobRuntime.
To make sure, add a transform to your htcondor schedd config:

    DefaultRuntime = 14400
    JOB_TRANSFORM_NAMES = add_runtimes

    JOB_TRANSFORM_add_runtimes @=end
        # set default runtime
        DEFAULT JobRuntime $(DefaultRuntime)
    @end


### execution points

`plenty-control` needs to change the `START` condition of the execution points.
Add a variable `StartJobs`, and add it to your `START` condition.

    START = $(StartJobs)

Then, make StartJobs runtime-settable:

    # RUNTIME_CONFIG_ADMIN = $(CONDOR_HOST)
    ENABLE_RUNTIME_CONFIG = True
    STARTD.SETTABLE_ATTRS_ADMINISTRATOR = StartJobs

`StartJobs` will then be used to limit the accepted job runtime for each individual execution point.

