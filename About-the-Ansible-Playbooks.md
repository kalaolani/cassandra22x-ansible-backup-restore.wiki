# General Cassandra Automation Playbooks

## Cassandra Automation Playbooks

### Playbook to restart all target nodes
/etc/ansible/playbooks/cassandra22x/operate_restart.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restart.yml --extra-vars "target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restart.yml --extra-vars "target=cluster22"
```

### Playbook to run a rolling restart of all target nodes
/etc/ansible/playbooks/cassandra22x/operate_rolling_restart.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_restart.yml --extra-vars "target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_rolling_restart.yml --extra-vars "target=cluster22"
```

### Playbook to start all target nodes
/etc/ansible/playbooks/cassandra22x/operate_start_cluster.yml
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_start_cluster.yml --extra-vars "target=ansible_inventory_hosts"
* Replace target=ansible_inventory_hosts with the ansible inventory group.
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_start_cluster.yml --extra-vars "target=cluster22"
```

### Playbook to stop all target nodes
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

### Playbook to create a snapshot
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

Sample nodetool listsnapshots output for cluster22 showing the snapshot.
```
[root@cass1 ~]# nodetool listsnapshots
Snapshot Details:
Snapshot name       Keyspace name                Column family name           True size          Size on disk
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_distributed           parent_repair_history        0 bytes            602.83 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_distributed           repair_history               24.08 MB           24.08 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   comments_by_user             0 bytes            45.78 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_playback_stats         0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_rating                 0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   videos                       0 bytes            445.17 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   tags_by_letter               0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   user_credentials             0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_ratings_by_user        0 bytes            2.16 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_recommendations        0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_event                  0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   users                        0 bytes            3.16 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   comments_by_video            0 bytes            44.97 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_ratings                0 bytes            87.21 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   videos_by_tag                0 bytes            640.07 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_recommendations_by_video0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   user_videos                  0 bytes            70.96 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   latest_videos                0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  roles                        0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  role_members                 0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  resource_role_permissons_index0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  role_permissions             0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_traces                sessions                     0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_traces                events                       0 bytes            13 bytes
```

### Playbooks to view snapshot metadata required to run other playbooks

operate_snapshot_get_all.yml - Playbook to get all snapshots based on ansible yaml metadata existence
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_all.yml --extra-vars "target=ansible_inventory_hosts"

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_all.yml --extra-vars "target=cluster22"
```
Partial Example Output:
```
PLAY [cluster22] ***********************************************************************************************************************************************************************************
...
TASK [show snapshot_yml_list per cassandra node] ***************************************************************************************************************************************************
ok: [cass1.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass1.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass1.deltakappa.com/snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass1.deltakappa.com/snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9.yml"
    ]
}
ok: [cass2.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass2.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass2.deltakappa.com/snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass2.deltakappa.com/snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9.yml"
    ]
}
ok: [cass3.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass3.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass3.deltakappa.com/snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass3.deltakappa.com/snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9.yml"
    ]
}

PLAY RECAP *****************************************************************************************************************************************************************************************
cass1.deltakappa.com       : ok=4    changed=0    unreachable=0    failed=0
cass2.deltakappa.com       : ok=4    changed=0    unreachable=0    failed=0
cass3.deltakappa.com       : ok=4    changed=0    unreachable=0    failed=0
```

operate_snapshot_get_for_yml.yml - Playbook to get specific snapshot yaml metadata
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_for_yml.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml.yml"

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_for_yml.yml --extra-vars "target=cluster22 snapshot_yml=snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9.yml"
```
Partial Example Output:
```
...
TASK [show keyspaces in snapshot snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9] ********************************************************************************************************************
ok: [cass1.deltakappa.com -> 127.0.0.1] => {
    "msg": [
        "killrvideo",
        "system_auth",
        "system_distributed",
        "system",
        "system_traces"
    ]
}
ok: [cass2.deltakappa.com -> 127.0.0.1] => {
    "msg": [
        "killrvideo",
        "system_auth",
        "system_distributed",
        "system",
        "system_traces"
    ]
}
ok: [cass3.deltakappa.com -> 127.0.0.1] => {
    "msg": [
        "killrvideo",
        "system_auth",
        "system_distributed",
        "system",
        "system_traces"
    ]
}
...
```

operate_snapshot_get_metadata.yml - Finds the most recent snapshot and show some basic metadata
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_metadata.yml --extra-vars "target=ansible_inventory_hosts"

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_metadata.yml --extra-vars "target=cluster22"
```
Partial Example Output:
```
...
TASK [find the current most recent snapshot_yml] ********************************************************************************************************************************************************************
ok: [cass1.deltakappa.com -> 127.0.0.1]

TASK [include the /etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass1.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml vars] ***************************************************************
ok: [cass1.deltakappa.com -> 127.0.0.1]

TASK [show keyspaces in snapshot snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0] *************************************************************************************************************************************
ok: [cass1.deltakappa.com -> 127.0.0.1] => {
    "msg": [
        "killrvideo",
        "system_auth",
        "system_distributed",
        "system",
        "system_traces"
    ]
}
...
```

### Playbooks to clear snapshots
#### clear specific
operate_snapshot_clear.yml - clears the snapshot (for all keyspaces) from cassandra, {{ cassandra22x_local_archive_path }}, and {{ cassandra22x_log_path }}
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear.yml --extra-vars "target=cluster22 snapshot_yml=snapshot_yml"

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear.yml --extra-vars "target=cluster22 snapshot_yml=snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9.yml"
```

Example to see that the snapshot is removed from ansible vars:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_all.yml --extra-vars "target=cluster22"
```
```
ok: [cass1.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass1.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass1.deltakappa.com/snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3.yml"
    ]
}
ok: [cass2.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass2.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass2.deltakappa.com/snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3.yml"
    ]
}
ok: [cass3.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass3.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml",
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass3.deltakappa.com/snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3.yml"
    ]
}
```

Example to see that the snapshot is removed from cassandra:
```
[root@ansible ~]# ansible cluster22 -a "nodetool listsnapshots"
cass2.deltakappa.com | CHANGED | rc=0 >>
Snapshot Details:
Snapshot name       Keyspace name                Column family name           True size          Size on disk
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_distributed           parent_repair_history        0 bytes            602.83 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_distributed           repair_history               23.99 MB           23.99 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   comments_by_user             0 bytes            45.78 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_playback_stats         0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_rating                 0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   videos                       0 bytes            445.17 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   tags_by_letter               0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   user_credentials             0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_ratings_by_user        0 bytes            2.16 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_recommendations        0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_event                  0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   users                        0 bytes            3.16 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   comments_by_video            0 bytes            44.97 MB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_ratings                0 bytes            87.21 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   videos_by_tag                0 bytes            640.07 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   video_recommendations_by_video0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   user_videos                  0 bytes            70.96 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3killrvideo                   latest_videos                0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  roles                        0 bytes            4.81 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  role_members                 0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  resource_role_permissons_index0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_auth                  role_permissions             0 bytes            13 bytes
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_traces                sessions                     0 bytes            9.93 KB
snapshot_b7a1189a-b10c-4e6b-81b1-d3a94ab260e3system_traces                events                       0 bytes            65.28 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_distributed           parent_repair_history        0 bytes            602.83 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_distributed           repair_history               0 bytes            23.26 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   comments_by_user             0 bytes            45.78 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_playback_stats         0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_rating                 0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   videos                       0 bytes            445.17 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   tags_by_letter               0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   user_credentials             0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_ratings_by_user        0 bytes            2.16 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_recommendations        0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_event                  0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   users                        0 bytes            3.16 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   comments_by_video            0 bytes            44.97 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_ratings                0 bytes            87.21 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   videos_by_tag                0 bytes            640.07 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_recommendations_by_video0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   user_videos                  0 bytes            70.96 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   latest_videos                0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  roles                        0 bytes            4.81 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  role_members                 0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  resource_role_permissons_index0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  role_permissions             0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_traces                sessions                     0 bytes            9.93 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_traces                events                       0 bytes            65.28 KB

Total TrueDiskSpaceUsed: 23.99 MB

[same for the other 2 nodes]
...
```

Example to see that the {{ cassandra22x_local_archive_path }} is cleared for the snapshot:
```
[root@ansible ~]# ansible cluster22 -m shell -a "find {{ cassandra22x_local_archive_path }} -name '*snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9*'"
cass1.deltakappa.com | CHANGED | rc=0 >>


cass3.deltakappa.com | CHANGED | rc=0 >>


cass2.deltakappa.com | CHANGED | rc=0 >>
```

Example to see that the {{ cassandra22x_log_path }} is cleared for the snapshot:
```
[root@ansible ~]# ansible cluster22 -m shell -a "find {{ cassandra22x_log_path }} -name '*snapshot_8b23fa9e-d07f-41e2-9f19-2e037cbf7be9*'"
cass2.deltakappa.com | CHANGED | rc=0 >>


cass3.deltakappa.com | CHANGED | rc=0 >>


cass1.deltakappa.com | CHANGED | rc=0 >>
```

#### clear all but the latest
operate_snapshot_clear_all_but_latest.yml - clears the snapshot (for all keyspaces) from cassandra, {{ cassandra22x_local_archive_path }}, and {{ cassandra22x_log_path }}
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear_all_but_latest.yml --extra-vars "target=ansible_inventory_hosts"

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_clear_all_but_latest.yml --extra-vars "target=cluster22"
```

Example to see that the snapshot is removed from ansible vars:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_snapshot_get_all.yml --extra-vars "target=cluster22"
...
ok: [cass1.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass1.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml"
    ]
}
ok: [cass2.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass2.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml"
    ]
}
ok: [cass3.deltakappa.com] => {
    "msg": [
        "/etc/ansible/roles/cassandra22x_restore/vars/cluster22/cass3.deltakappa.com/snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0.yml"
    ]
}
...
```

Example to see that the snapshot is removed from cassandra:
```
[root@ansible ~]# ansible cluster22 -a "nodetool listsnapshots"
cass1.deltakappa.com | CHANGED | rc=0 >>
Snapshot Details:
Snapshot name       Keyspace name                Column family name           True size          Size on disk
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_distributed           parent_repair_history        0 bytes            602.83 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_distributed           repair_history               0 bytes            23.55 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   comments_by_user             0 bytes            45.78 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_playback_stats         0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_rating                 0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   videos                       0 bytes            445.17 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   tags_by_letter               0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   user_credentials             0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_ratings_by_user        0 bytes            2.16 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_recommendations        0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_event                  0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   users                        0 bytes            3.16 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   comments_by_video            0 bytes            44.97 MB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_ratings                0 bytes            87.21 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   videos_by_tag                0 bytes            640.07 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   video_recommendations_by_video0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   user_videos                  0 bytes            70.96 KB
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0killrvideo                   latest_videos                0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  roles                        0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  role_members                 0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  resource_role_permissons_index0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_auth                  role_permissions             0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_traces                sessions                     0 bytes            13 bytes
snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0system_traces                events                       0 bytes            13 bytes

Total TrueDiskSpaceUsed: 0 bytes

[same for the other 2 nodes]
...
```

Example to see that the {{ cassandra22x_local_archive_path }} is cleared for the snapshot:
```
[root@ansible ~]# ansible cluster22 -m shell -a "find {{ cassandra22x_local_archive_path }} -name '*snapshot_*' -not -name 'snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0*'"
cass1.deltakappa.com | CHANGED | rc=0 >>


cass3.deltakappa.com | CHANGED | rc=0 >>


cass2.deltakappa.com | CHANGED | rc=0 >>
```

Example to see that the {{ cassandra22x_log_path }} is cleared for the snapshot:
```
[root@ansible ~]# ansible cluster22 -m shell -a "find {{ cassandra22x_log_path }} -name '*snapshot_*' -not -name 'snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0*'"
cass3.deltakappa.com | CHANGED | rc=0 >>


cass2.deltakappa.com | CHANGED | rc=0 >>


cass1.deltakappa.com | CHANGED | rc=0 >>

```

### Playbook to rsync the local archive to the remote archive
#### This playbook is currently not required for any use case.
operate_archive_rsync.yml - rsync the local archive to the remote archive


## Restore Automation Playbooks Single Cluster
All of these playbooks require ansible yaml metadata existence and the proper state of the live snapshot or local archive snapshot.

### Playbook to restore a cassandra snapshot on the same cluster (nodes)
operate_restore_local_snapshot_keyspace.yml - this playbook will restore a cassandra keyspace snapshot to a live keyspace when the src and dest cluster are the same

notes: 
* make sure to start all writers and truncate the tables before executing
* or 
* make sure to gracefully stop the cluster and remove all live sstable files for all tables and start the cluster before executing

ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_snapshot_keyspace.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_snapshot_keyspace.yml --extra-vars "target=cluster22 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```
    
### Playbook to restore a cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_local_snapshot_keyspace_new_schema.yml - this playbook will restore a cassandra snapshot to a keyspace when the src and dest cluster are the same

notes: 
* make sure to drop the keyspace before executing

ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_snapshot_keyspace_new_schema.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Exmaple:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_snapshot_keyspace_new_schema.yml --extra-vars "target=cluster22 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```
    
### Playbook to restore a local archived cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_local_archive_snapshot_keyspace_new_schema.yml - this playbook will restore a local archive snapshot to a keyspace when the src and dest cluster are the same

notes: 
* make sure to drop the keyspace before executing

ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_archive_snapshot_keyspace_new_schema.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Exmaple:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_archive_snapshot_keyspace_new_schema.yml --extra-vars "target=cluster22 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```

### Playbook to restore a remote archived cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_remote_archive_snapshot_keyspace_new_schema.yml
note: ansible yamls must be available


## Restore Automation Playbooks Single Cluster
All of these playbooks require ansible yaml metadata existence and the proper state of the live snapshot or local archive snapshot.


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