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
* ansible yamls must be available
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
* ansible yamls must be available

ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_snapshot_keyspace_new_schema.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Exmaple:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_snapshot_keyspace_new_schema.yml --extra-vars "target=cluster22 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```
    
### Playbook to restore a local archived cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_local_archive_snapshot_keyspace_new_schema.yml - this playbook will restore a local archive snapshot to a keyspace when the src and dest cluster are the same

notes: 
* make sure to drop the keyspace before executing
* ansible yamls must be available

ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_archive_snapshot_keyspace_new_schema.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Exmaple:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_local_archive_snapshot_keyspace_new_schema.yml --extra-vars "target=cluster22 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```

### Playbook to restore a remote archived cassandra snapshot to a new schema on the same cluster (nodes)
operate_restore_remote_archive_snapshot_keyspace_new_schema.yml
notes: 
* make sure to drop the keyspace before executing
* ansible yamls must be available

ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_remote_archive_snapshot_keyspace_new_schema.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Exmaple:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_remote_archive_snapshot_keyspace_new_schema.yml --extra-vars "target=cluster22 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```

## Restore Automation Playbooks Between Clusters
All of these playbooks require ansible yaml metadata existence and the proper state of the source cluster remote archive snapshot for access by the target cluster nodes.

There are three basic scenarios for restroing a foreign cluster (source cluster) to another cluster (destination cluster) of the same or differing topologies.
Same Topology Approaches...
1. Copy the Ring from the src cluster to a "new" dest cluster then restore keyspaces from the src cluster remote archive snapshot to the dest cluster. This approach requires a matching topology for the source and destinaton clusters.
2. Create a new schema for a keyspace and then use sstableloader to load src cluster sstables from ALL nodes to an exsiting dest cluster. This approach requires a matching topology for the source and destinaton clusters and requires a dest cluster than can handle a loader running per dest cluster node without causing issues.
Differing Topology Approach...
3. Create a new schema for a keyspace and then use sstableloader to load src cluster sstables from ALL nodes to an exsiting dest cluster. This approach requires a matching topology for the source and destinaton clusters and requires a dest cluster than can handle a loader running per dest cluster node without causing issues.

Important Note: While 2 and 3 are identical in summary, the variable setup for node mapping is quite different.

### Playbooks to copy a token ring and keyspace(s) from a src cluster to a new dest cluster (same topology)
Copy the Ring from the src cluster to a "new" dest cluster then restore keyspaces from the src cluster remote archive snapshot to the dest cluster. This approach requires a matching topology for the source and destinaton clusters. This requires the use of three playbooks.

For the example below, cluster22 is configured as the src cluster, and cluster220 is configured as the dest cluster.

TODO ... document how to on variables.

1. Restore the token ring playbook
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_copy_ring.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml"

Exmaple:

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_copy_ring.yml --extra-vars "target=cluster220 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```

2. Restore keyspaces (repeat this step for each keyspace you wish to restore)
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_copy_ring_for_keyspace.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Exmaple:

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_copy_ring_for_keyspace.yml --extra-vars "target=cluster220 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```

3. Clean up the snapshot (after all keyspaces are restore clean up the src cluster snapshot files from the dest cluster)
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_clean_up.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml src_cluster_node_map_dict=true|false" 

Exmaple:

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_clean_up.yml --extra-vars "target=cluster220 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml src_cluster_node_map_dict=false" 
```

note: Always set src_cluster_node_map_dict=false, when the src and dest cluster have matching topologies.

### Playbooks copy (a) keyspace(s) from a src cluster to a new dest cluster (same topology)
Copying one or more keyspaces from a src cluster remote archive snapshot to the dest cluster. This approach requires a matching topology for the source and destinaton clusters. This requires the use of three playbooks.

TODO ... document how to on variables.

1. Restore the required metadata
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_logs.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml"

Exmaple:

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_logs.yml --extra-vars "target=cluster220 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```

2. Restore the required metadata
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_for_keyspace.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Exmaple:

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_for_keyspace.yml --extra-vars "target=cluster220 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml"
```

3. Clean up the snapshot (after all keyspaces are restore clean up the src cluster snapshot files from the dest cluster)
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_clean_up.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml src_cluster_node_map_dict=true|false" 

Exmaple:

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_clean_up.yml --extra-vars "target=cluster220 snapshot_keyspace_yml=snapshot_e6d8938e-3f79-4362-9be2-798b7659bda0_killrvideo.yml src_cluster_node_map_dict=false" 
```

note: Always set src_cluster_node_map_dict=false, when the src and dest cluster have matching topologies.

### Playbooks copy (a) keyspace(s) from a src cluster to a new dest cluster (different topologies)
Using the cassandra22x_src_cluster_node_map_dict variable to map many src nodes to 1 or more dest node(s) supporting src and dest cluster with different typologies.

Example: cluster220 (cass10, cass20, cass30 nodes) is the src cluster and clusterx (cassx node) is the dest cluster.

TODO ... document how to on variables.

1. Restore a src cluster keyspace schema to a dest cluster wo/ identical ring
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_for_keyspace_using_map_dict.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_for_keyspace_using_map_dict.yml --extra-vars "target=clusterx snapshot_keyspace_yml=snapshot_0e43736d-8a81-45a3-a407-8a011617e624_killrvideo.yml"
```

2. Restore a src cluster keyspace data into a dest cluster new schema wo/ identical ring
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_for_keyspace_sstableloadeer_using_map_dict.yml --extra-vars "target=ansible_inventory_hosts snapshot_keyspace_yml=snapshot_keyspace_yml"

Example:
```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_for_keyspace_sstableloadeer_using_map_dict.yml --extra-vars "target=clusterx snapshot_keyspace_yml=snapshot_0e43736d-8a81-45a3-a407-8a011617e624_killrvideo.yml"
```

3. Clean up the snapshot
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_clean_up.yml --extra-vars "target=ansible_inventory_hosts snapshot_yml=snapshot_yml src_cluster_node_map_dict=true|false" 

Exmaple:

```
ansible-playbook /etc/ansible/playbooks/cassandra22x/operate_restore_src_dest_cluster_snapshot_clean_up.yml --extra-vars "--extra-vars "target=clusterx snapshot_keyspace_yml=snapshot_0e43736d-8a81-45a3-a407-8a011617e624_killrvideo.yml src_cluster_node_map_dict=true"
```

note: Always set src_cluster_node_map_dict=true, when the src and dest cluster have topologies are different.