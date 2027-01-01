# AWS EBS Snapshot and Restore Lab

I practised backing up and restoring the disk of my Ubuntu EC2 server on AWS.

## What I did

- Started my Ubuntu EC2 instance.
- Created an EBS snapshot of its root volume and waited until it showed 100% Completed.
- Created a new volume from the snapshot in the same Availability Zone as the instance.
- Attached the restored volume to the instance.
- Connected to Ubuntu using SSH and verified the restored disk with `lsblk`.
- Cleaned up after the lab: detached and deleted the restored volume, deleted the snapshot, and stopped the instance.

## Lessons learned

- A volume can only attach to an instance in the same Availability Zone.
- If a device name is already in use, choose another available device name.
- Always verify inside Linux, not only in the AWS console.
- Delete temporary volumes and snapshots after practice to control cost.

## Screenshots

![EBS snapshot completed](images/01-ebs-snapshot-completed.png)

![Restored volume attached](images/02-restored-volume-attached.png)

![Two disks verified with lsblk](images/03-lsblk-two-disks.png)
