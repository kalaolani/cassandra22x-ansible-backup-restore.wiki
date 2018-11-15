# Snapshot Playbooks
## Playbook to create a snapshot.

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot.yml --extra-vars "target=target=ansible_inventory_hosts snapshot_uuid=$(uuidgen)"
```

* Replace target=ansible_inventory_hosts with the ansible inventory group.
* The extra variable snapshot_uuid=$(uuidgen) allows for a global snapshot name.

Example: 
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot.yml --extra-vars "target=cluster22 snapshot_uuid=$(uuidgen)"
```

This creates a cluster global snapshot for the ansible inventory group cluster22 using the name pattern snapshot_uuid, i. e. snapshot_af77b009-9116-48e8-96be-edaccaa362b7.

## Playbooks to view snapshot metadata required to run other playbooks.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_metadata.yml --extra-vars "target=target=ansible_inventory_hosts"
```
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_all.yml --extra-vars "target=target=ansible_inventory_hosts"
```
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_for_yml.yml --extra-vars "target=target=ansible_inventory_hosts snapshot_yml=snapshot_yml"
```

## Playbooks to clear snapshots.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear.yml --extra-vars "target=target=ansible_inventory_hosts snapshot_yml=snapshot_yml"
```
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear_all_but_latest.yml --extra-vars "target=target=ansible_inventory_hosts"
```
# Repair Automation Playbooks
## Playbook to run a rolling full partitioner-range repair.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_full_partitioner-range_repair_by_node.yml --extra-vars "target=target=ansible_inventory_hosts"
```
* Replace target=ansible_inventory_hosts with the ansible inventory group.