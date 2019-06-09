1. MongoDB out-of-memory error.
Although not recommended on SSD, it seems allocating swap disc on EC2 Ubuntu is a suitable fix for this temporary import stress. Created 40GB /swapfile for this purpose, and upgraded EC2 to c5.4xlarge.

2. MongoDB crashed likely due to the previous error. Restarted first with mongod --repair, then by Bitnami script.
3. Subsequently "MongoError: Topology was destroyed" while accessing API. Fixed by new deployment of API service.
4. Hard hitting API caused timeout. Updated task definition of ECS.