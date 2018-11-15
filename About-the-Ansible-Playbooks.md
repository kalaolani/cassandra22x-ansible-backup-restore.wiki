# General Cassandra Automation Playbooks

## Cassandra Automation Playbooks

### Playbook to restart all target nodes.
/etc/ansible/playbooks/cassandra22x/operate_restart.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restart.yml --extra-vars "target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restart.yml --extra-vars "target=cluster22"
```

### Playbook to run a rolling restart of all target nodes.
/etc/ansible/playbooks/cassandra22x/operate_rolling_restart.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_restart.yml --extra-vars "target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_restart.yml --extra-vars "target=cluster22"
```

### Playbook to start all target nodes.
/etc/ansible/playbooks/cassandra22x/operate_start_cluster.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_start_cluster.yml --extra-vars "target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_start_cluster.yml --extra-vars "target=cluster22"
```

### Playbook to stop all target nodes.
/etc/ansible/playbooks/cassandra22x/operate_stop_cluster.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_stop_cluster.yml --extra-vars "target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_stop_cluster.yml --extra-vars "target=cluster22"
```

## Repair Automation Playbooks

### Playbook to run a rolling full partitioner-range repair per node
/etc/ansible/playbooks/cassandra22x/operate_rolling_full_partitioner-range_repair_by_node.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_full_partitioner-range_repair_by_node.yml --extra-vars "target=target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_full_partitioner-range_repair_by_node.yml --extra-vars "target=cluster22"
```
* Repair activity is logged on each node in {{ cassandra22x_log_path }}/partitioner-range_repair.log

### Playbook to run a rolling full partitioner-range repair per node for a specific keyspace
operate_rolling_full_partitioner-range_repair_by_node_for_keyspace.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_full_partitioner-range_repair_by_node_for_keyspace.yml --extra-vars "target=ansible_inventory_hosts keyspace_name=keyspace_name"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
* Replace keyspace_name=keyspace_name with the keyspace that is the target of the repair.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_full_partitioner-range_repair_by_node_for_keyspace.yml --extra-vars "target=cluster22 keyspace_name=killrvideo"
```
* Repair activity is logged on each node in {{ cassandra22x_log_path }}/partitioner-range_repair_{{ keyspace_name }}.log

## Snapshot Automation Playbooks

### Playbook to create a snapshot.
/etc/ansible/playbooks/cassandra22x/operate_snapshot.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot.yml --extra-vars "target=target=ansible_inventory_hosts snapshot_uuid=$(uuidgen)"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
* The extra variable snapshot_uuid=$(uuidgen) allows for a global snapshot name.

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot.yml --extra-vars "target=cluster22 snapshot_uuid=$(uuidgen)"
```
Partial Example Output:
```
PLAY [cluster22] ***********************************************************************************************************************************************************************************

TASK [Gathering Facts] *****************************************************************************************************************************************************************************
ok: [cass3.deltakappa.com]
ok: [cass1.deltakappa.com]
ok: [cass2.deltakappa.com]
...
TASK [operate_snapshot.yml play start and end date times] ******************************************************************************************************************************************
ok: [cass1.deltakappa.com] => {
    "msg": "start_date_time: 20181115-102755 & end_date_time: 20181115-102906 for operate_snapshot.yml playbook executed against cluster22"
}
ok: [cass2.deltakappa.com] => {
    "msg": "start_date_time: 20181115-102755 & end_date_time: 20181115-102906 for operate_snapshot.yml playbook executed against cluster22"
}
ok: [cass3.deltakappa.com] => {
    "msg": "start_date_time: 20181115-102755 & end_date_time: 20181115-102906 for operate_snapshot.yml playbook executed against cluster22"
}

TASK [snapshot confirm message] ********************************************************************************************************************************************************************
ok: [cass1.deltakappa.com] => {
    "msg": "Snapshot created... snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3 for these keyspaces [u'killrvideo', u'system_auth', u'system_distributed', u'system', u'system_traces'] for cluster22"
}
ok: [cass2.deltakappa.com] => {
    "msg": "Snapshot created... snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3 for these keyspaces [u'killrvideo', u'system_auth', u'system_distributed', u'system', u'system_traces'] for cluster22"
}
ok: [cass3.deltakappa.com] => {
    "msg": "Snapshot created... snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3 for these keyspaces [u'killrvideo', u'system_auth', u'system_distributed', u'system', u'system_traces'] for cluster22"
}

PLAY RECAP *****************************************************************************************************************************************************************************************
cass1.deltakappa.com       : ok=92   changed=63   unreachable=0    failed=0
cass2.deltakappa.com       : ok=92   changed=63   unreachable=0    failed=0
cass3.deltakappa.com       : ok=92   changed=63   unreachable=0    failed=0
```
The name of the global cassandra snapshot created for cluster22 is "snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3" and the keyspaces included are killrvideo, system_auth, system_distributed, system, and system_traces. Resulting in these yaml files for this exmaple.
* snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3.yml
* snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3_killrvideo.yml
* snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3_system_auth.yml
* snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3_system_distributed.yml
* snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3_system.yml
* snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3_system_traces.yml

Each node will have the metadata required for ansible restore located in {{ cassandra22x_restore_vars }}, which is "{{ cassandra22x_restore_vars }}/{{ cassandra22x_environment }}/{{ inventory_hostname }}.
Where {{ inventory_hostname }} for the example is repeated for the following nodes.
* cass1.deltakappa.com
* cass2.deltakappa.com
* cass3.deltakappa.com

### Playbooks to view snapshot metadata required to run other playbooks.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_metadata.yml --extra-vars "target=target=ansible_inventory_hosts"
```
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_all.yml --extra-vars "target=target=ansible_inventory_hosts"
```
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_for_yml.yml --extra-vars "target=target=ansible_inventory_hosts snapshot_yml=snapshot_yml"
```

### Playbooks to clear snapshots.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear.yml --extra-vars "target=target=ansible_inventory_hosts snapshot_yml=snapshot_yml"
```
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear_all_but_latest.yml --extra-vars "target=target=ansible_inventory_hosts"
```

### Playbook to rsynce the local archive to the remote archive
operate_archive_rsync.yml

## Restore Automation Playbooks

### Playbook to restore a cassandra snapshot on the same cluster (nodes)
operate_restore_local_snapshot_keyspace.yml
### Playbook to restore a cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_local_snapshot_new_schema.yml
### Playbook to restore a local archived cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_local_archive_snapshot_new_schema.yml 
note: ansible yamls must be available
### Playbook to restore a remote archived cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_remote_archive_snapshot_new_schema.yml
note: ansible yamls must be available

### Playbooks to copy a token ring and keyspaces from a src cluster to a new dest cluster.
1. Restore the token ring
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_copy_ring.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml"
```
2. Restore keyspaces
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_copy_ring_for_keyspace.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"
```
3. Clean up the snapshot
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/role_test_restore_src_dest_cluster_snapshot_clean_up.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml src_cluster_node_map_dict=true|false" 
```
### Playbooks to copy a token ring and keyspaces from a src cluster to a new dest cluster using the cassandra22x_src_cluster_node_map_dict variable to map many src nodes to 1 or more dest node(s) supporting src and dest cluster with different typologies.

1. Restore a src cluster keyspace schema to a dest cluster wo/ identical ring
operate_restore_src_dest_cluster_snapshot_for_keyspace_using_map_dict.yml

2. Restore a src cluster keyspace data into a dest cluster new schema wo/ identical ring
operate_restore_src_dest_cluster_snapshot_for_keyspace_sstableloadeer_using_map_dict.yml

3. Clean up the snapshot
operate_restore_src_dest_cluster_snapshot_clean_up.yml

### Playbook to [short desc]
/etc/ansible/playbooks/cassandra22x/playbook.yml

ansible-playbook /etc/ansible/playbooks/cassandra22x/playbook.yml --extra-vars "target=ansible_inventory_hosts"

* Replace target=ansible_inventory_hosts with the ansible inventory group.

Example: 
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/playbook.yml --extra-vars "target=ansible_inventory_hosts"
```