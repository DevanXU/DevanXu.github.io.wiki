### Setup

* Install Docker

  ```shell
  sudo apt install docker
  ```

  ```shell
  sudo groupadd docker
  sudo usermod -aG $USER
  ```

* Configure VMs

  [在virtualbox使多台ubuntu虚拟机位于同一局域网](https://blog.csdn.net/henni_719/article/details/77746317)

* ​



### Deployment

* Create Cluster

  ```shell
  # on master/manager node
  docker swarm init
  ```

  ```shell
  # on slave/worker node
  # run "docker swarm join-token manager" to get $token and $IP
  # run below command on slave/worker node to join swarm
  docker swarm join --token $token $IP:2377
  ```

* Create Network

  ```shell
  docker network create -d overlay <network>
  ```

* Create Service

  ```
  docker service create --name <svc_name> [--network <network>] --replicas <num> -p <port:target_port> <image>
  ```


* Test

  ```
  curl docker:<port>
  ```

  ​