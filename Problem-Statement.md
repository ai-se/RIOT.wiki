**Given**
- A DAG graph representing the workflow of a complex job, such as
![](https://cdn.pbrd.co/images/2iQRYoutR.png)

- Several Virtual machines (within/across different physical machines, or hosts)
VM differences in memory, mips, networking, storage, etc.
![](https://cdn.pbrd.co/images/2iTryixWz.png)

**Task**
- Assign each task into one vm

**Objective**
- minimize makespan (clock of last finished task)
- minimize total cost (different vms have different price)

**Constraints**
- Workflow in DAG
- VM limited memory/bandwidth/...
