Follow the steps
```
1. Loging to the one node of your node using command
]# vagrant ssh swarmnode1

2. To add another node to cluster.
]#docker swarm join --advertise-addr 10.0.8.20 --listen-addr 10.0.8.20:2377 --token `cat /vagrant/token` 10.0.8.20:2377

3. Bring up the app
]# /usr/local/bin/docker-compose -f /home/vagrant/docker-compose.yaml up -d
```