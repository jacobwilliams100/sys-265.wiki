1. This screenshot shows the use of the named domain admin on wks01 to create files in the new dfs1 and dfs2 shares on dfs01-jacob and dfs02-jacob.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/94ee6a8b-a31d-4db5-a5bd-498a7b0f4b48)

It is also accessible via GUI

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/94dd00d1-7c5e-43a8-a717-1e0700dc692c)

---

2. This screenshot shows the domain DFS namespace with MGMT01 as nameserver. It is enabled and ready to go.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/1e6a8399-5dbd-46ff-87e0-34ce100c0993)

---

3. This screenshot shows the creation of a new file on the DFS Namespace, and its replication across all replication target folders. Changes made on dfs01 will replicate throughout all connected volumes.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/bd3f48ba-b18d-4e3e-b649-6a6d7b1f19f8)

---

4. This screenshot shows that even though dfs01 is down, we can still access the share because it is still up on dfs02, and the contents are replicated between the volumes.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/2dc48cb8-d35f-45ca-b3e6-b0d16bec328e)

---

5. a) Explain briefly why DFS1’s local share is down and DFS2’s share & the DFS share are online? b) Also briefly explain why when the dfs share is initially assessed that only one of your test files appears?   


a) dfs1’s share is down because the host running it (dfs01-jacob) is offline and other hosts cannot access it. But the DFS share is still online because its contents were replicated to dfs2 via the SYS265 Replication Group.

b) The initial test of the dfs share only showed the first test file, dfs1.txt. This is because dfs01-jacob was chosen as the primary member of the Replication Group during setup. 
Files will be replicated from its share, dfs1. In the initial replication process, dfs2.txt on the dfs2 share on dfs01-jacob was replaced with the contents of dfs1 (dfs1.txt). Therefore, only dfs1.txt exists on the share.

---

6. These screenshots show the successful results of the test. Files created on dfs2 will also replicate to dfs1. The replication is 2-way.

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/f3c9cd6e-9923-4a03-a5b8-43e4bb16a056)

![image](https://github.com/jacobwilliams100/sys-265/assets/157998298/906d9fff-a022-4509-b4a7-005243be37ee)
