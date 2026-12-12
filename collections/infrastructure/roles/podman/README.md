# Podman

Ansible role for setting up [podman](https://podman.io) in Bluebanquise environment.

This role is compatible with HA clusters:
* For active/active configuration please refer to the documentation since you need create 'bundles' to launch your containers: [How to create pacemaker container bundles using podman](https://access.redhat.com/solutions/3871591).
* For active/passive cluster, it is possible to use systemd services to launch containers, and then use pacemaker to manage the systemd containers. An example of this is the registry container deployed by this role. Note that the clients of the registry should use a virtual IP address managed by pacemaker.

## Supported Platforms

* RedHat 8
* CentOS 8
* Ubuntu 18.04 & 20.04

## Requirements

Ansible 2.7 or higher is required for `defaults/main/*.yml` to work correctly.

## Known Limitations

- When firewalld is running, containers deployed with podman may lose connectivity if the firewall rules are reloaded with the `firewall-cmd --reload` command, due to non-persistent rules added by podman being lost. As a workaround, the following command should be used after reloading the firewall, it will restore container connectivity without having to re-deploy the containers:

- There is an issue between podman and pacemaker: if a privileged container is managed by a systemd service (e.g. using `podman generate systemd` command), the container may lose connectivity the first time that the service is started by pacemaker. To avoid this issue, use the user-mode networking for unprivileged containers, by adding `--net=slip4netns` to the `podman run` command in the service definition. For reference, see the template of the registry service.

```
podman network reload --all
```

## Variables

Variables for this role:

| variable | defaults/main/*.yml | type | description |
| -------- | ------------------- | ---- | ----------- |
| podman_configure | True | boolean | use default configuration when False, write config, when True |
| podman_configure_local_registry | False | boolean | starts a default local registry when True |
| podman_configure_ha | False | boolean | configure podman for a HA cluster |
| podman_users | { root: '100000:65535' } | dictionary | podman users that get uid mapping configured
| podman_manual_mapping | False | boolean | ansible managed /etc/subuid and /etc/subgid entries |
| podman_sudo_user | bluebanquise | String | BlueBanquise sudo user, can get uid mapping configured if listed in podman_users
| podman_search_registries | - 'docker.io' | items | list of registries that podman is pulling images from |
| podman_insecure_registries | [] | items | non TLS registries for podman, i.e. localhost:5000 |
| podman_blocked_registries | [] | items | blocked container registries |
| podman_local_registry_dir | "/var/lib/registry" | String | default local registry path when enabled |
| podman_local_registry_host| localhost | String | Registry host, useful for having a registry in HA
| podman_local_registry_port | 5000 | integer | port of the local registry when enabled |
| podman_registry_container_path | /var/www/html/images/registry-2.tgz | String | path of the container used to spawn to default local registry when enabled |
| podman_conf_cgroup_manager | 'systemd' | string | /etc/container/libpod.conf: cgroup_manager |
| podman_conf_events_logger | 'file' | string | /etc/container/libpod.conf: events_logger, due to podman error with journald, see [issue](https://github.com/containers/libpod/issues/3126) |
| podman_conf_namespace | '' | string | /etc/container/libpod.conf: namespace (=default namespace) |
| podman_storage_driver | 'overlay' | string | storage driver |
| podman_storage_mountopt | 'nodev' | string | storage driver mount options |
| podman_registry_enable_encryption | false | boolean | indicate TLS encrpyption for local registry, needs valid key and certificate |
| podman_registry_crt_path | '' | string | path where to find X.509 certificate |
| podman_registry_key_path | '' | string | path where to find private key for X.509 certificate |
| podman_sh_timeout | 30 | integer | Number of seconds to wait for podmansh logins |
| podman_watchdog_enable | false | Enable the watchdog to kill degraded pods. |
| podman_watchdog_path | /usr/local/bin/podman-watchdog.sh | Path to the watchdog script, executed via crontab. |
| podman_watchdog_time_grace | 20 | Time of grace to wait before killing new pods (minutes). |
| podman_watchdog_job_name | bb-podman-watchdog | Name of the cron job that manages the watchdog. |

## Dependencies

None.

## Example Playbook

For a basic setup with default values run:

```yaml
---
- hosts: management1
  vars:
    podman_configure_local_registry: True
    podman_users:
      root: '100000:65535'
      guest: '1000:1000'
      ...
    podman_insecure_registries:
      - 'localhost:5000'
    podman_search_registries:
      - 'registry.access.redhat.com'
  roles:
    - role: podman
```

## Local registry

In order to deploy the optionnal local registry, you must provide the container for it.
This is done wih the following steps from your local PC or from a server with Internet access:

* Using Docker

```shell
docker pull registry:2
docker save registry:2 | gzip > registry-2.tgz
scp registry-2 root@<management1>:/var/www/html/images/registry-2.tgz
```

* Using podman

```shell
podman pull registry:2
podman save registry:2 | gzip > registry-2.tgz
scp registry-2 root@<management1>:/var/www/html/images/registry-2.tgz
```

To deploy the local registry, you must customize the following variables when calling the role:

```yaml
podman_configure_local_registry: true

####################
# registries section
####################
podman_search_registries:
  - 'localhost:5000'
  - 'docker.io'
podman_insecure_registries:
  - 'localhost:5000'
podman_local_registry_dir: "/var/lib/registry"
podman_local_registry_host: localhost
podman_local_registry_port: 5000
podman_registry_container_path: "/var/www/html/images/registry-2.tgz"
podman_registry_container: "registry"
podman_registry_container_tag: "2"
podman_local_registry_owner: "root"
podman_local_registry_group: "root"
```

## Enable TLS encryption in local registry

To enable TLS encryption when deploying the local registry, you must customize the following variables when calling the role:

```
podman_registry_enable_encryption: true
podman_registry_crt_path: /etc/pki/tls/certs/registry.crt
podman_registry_key_path: /etc/pki/tls/private/registry.key
```

where the paths in `podman_registry_crt_path` and `podman_registry_key_path` must point to existing files representing the X.509 certificate and private key, respectively. The paths shown here are recommendations and may be changed.

### Watchdog to kill degraded pods

* Running podman pods may produce, over time, pods in the Degraded state.
* If these pods are managed by systemd, e.g. via Quadlets, then the service may not detect the Degraded state.`
* This role can optionally kill degradeded pods so that the failure state is detected by systemd (the service may restart the pod if so configured).
* The watchdog is implemented by a crontab job that runs every minute to check the state of pods, the name of the cron job is given by the `podman_watchdog_job_name` parameter.
* The behavior is managed by the `podman_watchdog_enabled` parameter: if the parameter is true, then the watchdog is deployed via a cron job. If the parameter is false, then the cron job is ensured to be absent.
* The role sets a time of grace to allow new pods time to be properly deployed before they are eligible for cleanup by the watchdog. The time of grace must account for the time it takes for new pods to move to "Running" state, as it is possible that the state becomes temporarily "Degraded" during a normal pod starting phase. The default 20 minutes (`podman_watchdog_time_grace` parameter) may be reduced if pods are expected to start quickly.

## License and Author

* Author:: @strus38

## Changelog

* 2.2.0: Add optional watchdog to kill degraded pods <gino.mcevoy@gmail.com>
* 2.1.4: Use podman default network mode on RedHat 10, while still using slirp4netns on other RedHat versions <loic.guibart@bull.com>
* 2.1.3: Add podmansh timeout variable <rafael.fonseca@bull.com>
* 2.1.1: Fix systemd for registry service to allow rc=2, use recommended Type=forking
* 2.1.0: Add support for TLS encryption in local registry. Neo Team <dl-fr-bds-hpc-neocore@eviden.com>
* 2.0.0: Updated registry format;Use handlers;Replace libpod.conf. Thiago Cardozo <boubee.thiago@gmail.com>
* 1.0.3: Adapt to hw os split. Benoit Leveugle <benoit.leveugle@gmail.com>
* 1.0.2: Fix services to match bb 2.0 format. Benoit Leveugle <benoit.leveugle@gmail.com>
* 1.0.1: Use slirp4netns to avoid error with HA. Giacomo Mc Evoy <gino.mcevoy@gmail.com>
* 1.0.0: Role creation. @strus38
