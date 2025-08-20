```
TL;DR:
Kubernetes (k3s distro) installation with a docker compose file and a additional container with
all required tools to manage Kubernetes. Also as helm and kubectl practice:
- Kubernetes dashboard
- Prometheus & grafana for monitoring
- pod for rutorrent as example how to share a folder
- create traefik ingress to access all services with domain name

All done in CLI with brief explanation of each command.
Aim for developers that need a quick solution to test their containers locally and skip hours of
learning theory and learn while actually experimenting on a small to almost cero footprint lab.
Works on PC or ARM (aarch64),
```
* [Getting Started](#getting-started)
* [Installing k8s](#k3s)
* [Tools container with Alpine’s All-In-One Kubernetes tools](#tools-container-with-alpines-all-in-one-kubernetes-tools)
* [Traefik Dashboard](#traefik-dashboard)
* [Helm packages](#helm-packages)
* [Kubernetes Dashboard](#kubernetes-dashboard)
* [Prometheus & Grafana](#prometheus--grafana)
* [Pod deployment (RuTorrent)](#pod-deployment)
* [Local Domain ](#local-domain)
* [Security considerations and conclusion](#security-considerations-and-conclusion)

## Description

The purpose is a quick Kubernetes (k8s) installation with just a few commands with a brief explanation of each step. All you need is Linux with docker compose to launch k8s cluster using k3s a fully compliant k8s distribution. Additionally  a pod configuration example, monitoring and Kubernetes Dashboard will be installed as example and  to practice some CLI (command line interface). This project started to help a couple of friends that need to practice simple deploys to test their microservices applications locally but they didn't feel comfortable enough with Linux command line so I suggest do it inside docker containers to keep their working environment and their OS clean and minimal as possible, also will be easy to start and stop or start over if necessary. Some commands may seem overcomplicated at first but will help you in case you want to automate deploys or use some provisioning tool.

#### Sum-up of our cluster

* Kubernetes in 2 containers launch with a docker compose file
* Kubernetes dashboard and Prometheus + grafana with helm repository (repo)
* rutorrent as example to launch a pod that shares a folder with your Linux host
* traefik dashboard enabled
* Alpine container with several tools installed to manage the cluster (Tools container)

<sub> _k8s is Kubernetes nickname and k3s is a k8s "distribution" , a preconfigured k8s system._ </sub>
![it's actually not that simple](./images/diagram.svg)

<sub>  _Oversimplified representation of our container "infrastructure"._ </sub>

## Getting Started
#### Requirements and assumptions:

- A basic knowledge of docker, containers , Kubernetes and it's differences between each other, a short video of 10min or less will do.
- Learn about yml and to create, delete and move between folders in Linux command line.
- Linux PC with docker-compose installed, could be a virtual machine or podmand instead of docker but this additional steps are out of the scope of this tutorial at the moment. It's always recommended to install docker or any other package from official OS repositories.
- Able to change to root user or understand command `sudo`.
- Install git to clone this repo (Optional).

### Prepare your work environment
This project consists in running commands on your preferred Linux terminal, is recommended to use 2 windows, one for your commands on `Linux host` (your usual Linux or your virtual machine) and other terminal window to run commands inside alpine Linux that has all needed tools.

Let's begin by create a folder then work from there or clone this rep:

```
mkdir k8s-proyect
cd k8s-proyect

#clone: (or download files to this folder as needed)
git clone https://github.com/eacli/easy-k8s.git
cd easy-k8s
```

This folder is going to be the `volume` shown in the image, from there you can have files for your alpine container and your host , so download to this folder docker-compose.yml or if you clone it take a quick look
Run:
```
cat docker-compose.yml
```
As you can see it's just a simple straightforward [docker compose file](https://docs.docker.com/reference/compose-file/) that launches 2 containers `server` and `agent` , server one prepares it self with different scripts than agent does, this is trigger by yaml key `command: server`.


### Installing k8s

A easy and quick way to start is with [K3s](https://github.com/k3s-io/k3s/blob/master/docker-compose.yml) a clever, simple and lightweight Kubernetes installation with all components configured, Kubernetes is pretty dynamic and can be configured in many ways with many different tools for many different purposes so the guys at k3s already did the task to figure it for a local easy installation. All this is possible inside docker container so your OS stays minimal and our cluster can be used, configured or even damaged but restored as fresh installed with a single command not affecting the regular use of your PC.

#### Steps:
First you need to download our [docker-compose.yml](./docker-compose.yml) file or clone this repo and "cd" into it (if you haven't yet of course, some people skip steps).
We edit this docker compose "recipe" to fit with our project, original file is from [k3s project on GitHub](https://github.com/k3s-io/k3s/blob/master/docker-compose.yml), in our case has ports to test dashboards GUI’s:

- traefik dashboard (port 9001)
- Kubernetes dashboard (port 30303)
- Grafana (port 30040)
- rutorrent ( few required ports exposed)

Also has a new network so we can connect alpines's container easily.

So let's start running commands , format is:
- > #comment or brief explanation starts with a "#"

- > commands in monospace font blocks to copy paste in terminal like:
``` echo "this is a echo command"  ```

### K3s:
Run docker compose with a variable so it's available for the docker-compose.yml file (variable: `${K3S_TOKEN:?err}`), [K3S_TOKEN](https://docs.k3s.io/cli/token#token-types) is a variable as a "password" for k3s server and agent, `docker compose up -d` will locate docker-compose.yml in the same folder and used as parameter or you can point to a file with -f flag to a file in any folder, flag -d is to detach and run in background independently from the that terminal.
```
# This is one single command (variable + docker) but you should set this in a file for further use if you want to 
# add more resources like agents or servers but is not our goal at the moment.
# note that it may take some time setting up wait a couple of minutes , replace folder path or "cd" to that folder:

K3S_TOKEN=${RANDOM}${RANDOM}${RANDOM} docker compose -f /Path to your Project/docker-compose.yml up  -d

#or

K3S_TOKEN=${RANDOM}${RANDOM}${RANDOM} docker compose  up  -d


```
K8s cluster is up!
```
#to stop Kubernetes cluster
K3S_TOKEN=${RANDOM}${RANDOM}${RANDOM} docker compose stop

#or once you're done with it just run this : (notice the -v to take down also any volume it creates)
K3S_TOKEN=${RANDOM}${RANDOM}${RANDOM} docker compose down -v
```

K8s is ready, no further configuration needed cause k3s handles all it's own setup, we only need to update config file that has credentials to control our cluster, since we are running server inside a container we need to access with `server-k3s` container IP, you can edit this file (kubeconfig.yml) manually and add the output of command `docker inspect  -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' server-k3s` , which  will inspect and filters output to show only IP address or do it directly with a Linux line editor command which will avoid errors like a typo also useful if you are launching or testing k8s constantly, this next command may seem weird but is just a regex to edit `kubeconfig.yaml` file, this regex match/search for characters "://" then every character till next ":", this will be replaced by the output of the docker inspect command and put it between "//" and ":" which were matched in the regex to be replaced:

```
#Check kubeconfig.yml , look for "server: https://127.0.0.1:6443"
cat kubeconfig.yaml

# this sed command change localhost IP inside container to container's external IP

sed "s;://.*:;://$(docker inspect  -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' server-k3s):;g" kubeconfig.yaml -i

#this works for any IP or even if was empty due some error, important cause when you
# make a configuration change to a service and run docker compose up to update it,
# the old container is removed and the new one joins the network under a different IP address but the same name
```
Check again your file with `cat` command as we did before `sed` command, URL is now updated.

### Tools container with Alpine’s All-In-One Kubernetes tools

Now that our `kubeconfig.yml` is ready for access k8s server container we need a `Tools container` to start using Kubernetes, we'll use a `alpine container` with [all tools](https://hub.docker.com/r/alpine/k8s) preinstalled, it needs to connect to same network that our k3s cluster and it's shared folder for easy access to k8s config file, it'll be run with bash as `entrypoint`, so if you exit from container it'll be stopped, it can be started or terminated later no worries k8s cluster doesn't depend on it they just share a folder and same network, we'll use this folder to run our `.yml` files:

```docker run -it --name alpine-k8s --network=k3s --volume ./:/apps  alpine/k8s:1.29.15 /bin/bash```

Now you are inside Alpine’s container!

In order to kubectl access Kubernetes with default config it need our credential file in a folder .kube in user's home folder , otherwise you need to point kubectl to a file or define a environment variable, so create folder and copy file with this oneliner command:

```
mkdir /root/.kube && cp kubeconfig.yaml /root/.kube/config
#note that concatenates both commands with "&&"
#that means if first command is successful 2nd one will run also
```
Test `Tools container` access to k8s , show services (svc) that has running  (note the -A in the command to get ALL namespaces) :

```kubectl get svc -A```

You should get a output like:
```
NAMESPACE     NAME             TYPE           CLUSTER-IP      EXTERNAL-IP             PORT(S)                      AGE
default       kubernetes       ClusterIP      10.43.0.1       <none>                  443/TCP                      2m25s
kube-system   kube-dns         ClusterIP      10.43.0.10      <none>                  53/UDP,53/TCP,9153/TCP       2m21s
kube-system   metrics-server   ClusterIP      10.43.133.243   <none>                  443/TCP                      2m21s
kube-system   traefik          LoadBalancer   10.43.224.6     172.18.0.2,172.18.0.3   80:32237/TCP,443:31376/TCP   64s
```
<sub> _Note ports for traefik service and it's namespace_ </sub>




This is `bash` shell CLI, I rater the advantage of `zsh` shell which provides auto-completion, very useful while learning cause will show you options available for kubectl commands , installation is optional:

```
apk update #updates repo database
apk add zsh  zsh-vcs # installs zsh and one component needed
```
There many configurations available for zsh , I like this is one with enough options but probably too minimal for old zsh users but will work just fine:
```
curl -Lo /etc/zsh/zshrc  https://grml.org/console/zshrc
#downloads configuration directly to /etc/zsh/zshrc
#which is the main global configuration for all users

# switch to zsh
zsh

#add kubectl completion:
source <(kubectl completion zsh)
# redirects output of command between parentheses
# to source command which apply immediately

#to make it permanent
kubectl completion zsh >> /etc/zsh/zshrc
# ">>" appends output of command to zshrc file

# test zsh auto-completion:
kubectl -n
# hit tab key twice and available namespaces for "-n" flag will
# show, use arrow keys to pick one then tab twice again to
# view some available kubectl commands in selected namespace

# this also works for zsh command history, it'll auto-complete
# based on previous commands ex:
# delete typed command in previous step then type "s" then
# up arrow and last command that starts with s character will
# complete, like "source" command we just run

```

now our container Tools is ready!
```
# to start it later
docker start alpine-k8s
#go inside to terminal:
docker exec -it  alpine-k8s zsh
# replace zsh with /bin/bash/ if you didn't install zsh

# to remove or delete container
docker rm alpine-k8s
# to stop alpine
docker stop alpine-k8s
# or just quit from it's CLI
```
Ideally you should build a custom "Tools container" image cause is not recommended to install packages on a running instance that is supposed to be volatile, I usually run like we just did then copy commands from `history` to dockerfile, is also possible do a `docker commit` that makes a images from a container but what you really want is to reproduce your work so is better to have it in a file that also works as documentation, otherwise you need to carry your image around and eventually will be old and deprecated.

### [Traefik Dashboard](https://doc.traefik.io/traefik/operations/dashboard/)

Let's enable traefik dashboard , use traefikDasboard.yml file, this is a `kind: HelmChartConfig` file cause k3s installs traefik with `helm`, apply it to traefik:

```
kubectl apply -f conf-files/traefikDashboard.yml
# may take a minute even when it says is done
```

Now traefik service has port 9000 exposed , so is listening inside pod on port 9000 and accessible outside in server-k3s in port 9000 which was mapped to port 9001 to our Linux host , picture it like this:

```
#   Linux host :9001 -> server-k3s :9000 -> pod :9000
#      - e.g.:
#   192.168.1.2:9001 -> 172.18.0.2:9000 -> 10.43.224.6:9000

#that's the IP I got so yours may differ,
#but in this tutorial you only need to know your Linux host IP
```


So check it exposed inside server-k3s with:
```
kubectl -n kube-system get svc

#in your browser go to:
http://<<your Linux host IP>>:9001

# some Linux distributions command "hostname -I" will show the IP, so should look something like
# http://192.168.1.2:9001
# or run:

ip route get 8.8.8.8 | head -1 | awk '{print $7}'
# that pipes ("|") or sends  output of "ip route" command to "head -1" which shows only first line
#then is piped with "|" again to "awk" that outputs or prints 7th column

```


[This dashboard](https://doc.traefik.io/traefik/operations/dashboard/) is useful for a simple debug or view traefik rules, K3s is all setup and ready to run your containers.

### Helm packages

k8s Cluster is ready now to install some [helm](https://helm.sh/) packages that are ready to run out of the box and you can modify them with required values according to your cluster setup. Very useful cause there are a bunch of packages for common used applications like PostgreSQL, Elasticsearch, WordPress, etc.

First add repos:

```
#add to local helm repo prometheus and grafana:
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
# also add k8s dashboard
helm repo add kubernetes-dashboard https://kubernetes.github.io/dashboard/
```

### Kubernetes Dashboard

This helm package installs and configures Kubernetes dashboard and some components to make it work like kubernetes-dashboard-api or kubernetes-dashboard-auth service, we need to install it then enable web access.

##### Installation:

```
# run:
helm repo update
# probably not necessary cause we just fetch it but is good practice to update before begin installation

helm upgrade --install kubernetes-dashboard kubernetes-dashboard/kubernetes-dashboard --create-namespace --namespace kubernetes-dashboard

#this command upgrades or installs if is not already installed, names it "kubernetes-dashboard" and will use
#repo  "kubernetes-dashboard/kubernetes-dashboard" note that helm is also creating a namespace
```
K8s dashboard is installed , it even shows a "welcome message" and instructions to wait a bit cause is finishing configuring , also a couple of instructions , first is a port to port forward , but this will provide access for localhost only which in our case is a container, that assumes you are running it bare-metal on your pc and we exposed ports to used them differently, second suggestion is to check services for namespace (`-n` flag) where is running.

```kubectl -n kubernetes-dashboard get svc```

This namespace has 5 services, we need to reach Kong-proxy port with our browser, it's a proxy that handles request to web and API (similar to traefik), k8s has few ways to access services, one of them is setting `TYPE` as "NodePort" instead of "ClusterIP" , we are going to "live" edit service with kubectl.


```
kubectl -n kubernetes-dashboard edit svc kubernetes-dashboard-kong-proxy
```
This takes you to a famous Linux editor "vi" which is default in several containers and Linux distros, you quit back to terminal by typing ":q" and enter, but first note that is a regular yaml file , move with arrow keys up and down and locate row with `type: ClusterIP` inside spec array (or list or sequence, etc) or go directly typing `/ClusterIP` and enter (case sensitive), to edit type `i` to start "insert mode" delete word ClusterIP with delete key or backspace (not so obvious for people not used to vi or CLI that tries to use the mouse) and type `NodePort` (important to type it with same capital letters) hit `esc` key to exit "insert mode", save and quit typing `:wq` (write & quit) if some typo or something deleted and file is not valid kubectl will reject changes and takes you back to editor, just quit without save with `:q!` and enter then try again.

This also can be accomplish with a kubectl command but we'll use that for next step that is to set a port for new value that is enable when NodePort is set, we'll use same port we used in docker compose file:
```
kubectl -n kubernetes-dashboard patch svc kubernetes-dashboard-kong-proxy  --type='json' -p '[{"op":"replace","path":"/spec/type","value":"NodePort"},{"op":"replace","path":"/spec/ports/0/nodePort","value":30303}]'
```
This will "patch" running configuration, basically is a json payload for k8s API that'll look for "type" value in that path and replace with value NodePort, in our case that's already done so will remain the same, then will do same for a new value that is enable `nodePort : <<some random number within default port range of k3s configuration>>`.

This also could be patched with a file just containing this 2 values, or could even be installed that way with a helm values file that is used for this types of changes, we'll use a helm's values file installing Kubernetes dashboard later.

So k8s dashboard is ready check it by open a web browser and go to:
```
http://<<your Linux IP>>:30303

#Service  redirects to httpS a error like:
# net::ERR_CERT_AUTHORITY_INVALID will appear
# this is cause cert is locally created by k8s and not certified
# internationally just click "advanced" then Proceed to (unsafe)
# ((Brave browser only, check google for how to do it in yours))
```

It guides you to create a "Bearer token" that you need to paste in that box, create a admin account:

```
kubectl apply -f conf-files/k8sDashboard-admin-user.yml
#bind your account to a role:
kubectl apply -f conf-files/k8sDashboard-role--admin-user.yml
#create token for this user
kubectl -n kubernetes-dashboard create token admin-user

#this outputs a hash so copy and paste in your new web dashboard
# some terminals adds a space or tab at the end or beginning of outputs
# so web page may give errors when you paste it with blank spaces
```

K8s dashboard is a more friendly way to manage a small local cluster but is always recommended to use CLI for a more granular use cause dashboard has limitations compared to kubectl.


### Prometheus & Grafana

This package installs pods for monitoring and gather metrics from all running pods and containers, also provides a alert system and grafana dashboards already configured but it's function and use is kind extensive and not the purpose of this tutorial , go to it's github for further info https://github.com/prometheus-community/helm-charts/ .

We are going to use a "values" file , first cause we need a small fix cause k3s configuration is different from regular k8s and all helm charts are designed to fit that, the particular case of this Prometheus stack wants to mount host file system , if I recall correctly to take metrics of `etcd` and other component but is not actually necessary to make it work so is disabled in k3s.
Additionally we could add `nodePort`trick and have it running once is done configuring.

>prometheusValues.yml:
```
prometheus-node-exporter:
  hostRootFsMount:
    enabled: false
grafana:
  service:
    type: NodePort
    nodePort: 30040
```
In this file we tell helm to set false hostRootFsMount for node-export and a change in grafana-service type to `NodePort` and set same fixed nodePort of our docker compose file.

#### Installation
```
helm upgrade --install prometheus prometheus-community/kube-prometheus-stack  --values conf-files/prometheusValues.yml
#give it some minutes, takes like ~5min in my rpi-cm4

#in the output message we see some instructions
kubectl --namespace default get pods -l "release=prometheus"
# checks pods running
kubectl --namespace default get secrets prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo
# shows grafana's admin user password
```
Grafana is ready so go and check in your browser at port :30040 (protocol http not httpS as k8s dashboard).

## Pod deployment

As scenario to create a pod for a service or container that needs to share a folder for some reason, like collect logs or to feed a service in container updating files , etc, we can use as example rutorrent a web for torrent client that requires a folder to download torrents and of course a easy way to have them out of a container, also needs some ports and brings kind of nostalgic feels cause it's been a while since I last installed or searched for a torrent but honestly can't see why someone would want it in k8s but is just a example , no point show you a random container that would need way more explanation on what and why it does than what actually does that is share a file. So anyways let's figure it out how to build our pod deployment.

So scenario to run rutorrent in k8s:

- has to share a folder, so we'll use a pod that has a volume share with it's host that in our case is container `server-k3s` which is currently sharing a folder with it's host that is our `Linux host`, see first image for reference, basically volume is same folder we have been sharing with Alpine’s container to access our files.
- expose ports that match our docker compose file
- create k8s service to access web and other ports required for rutorrent to communicate with trackers and such
- as bonus create a traefik ingress to access directly with domain name that we can fix to our IP locally

First is to locate a container image that is already working , found a one at [hub.docker.com](https://hub.docker.com/search?q=rutorrent&sort=updated_at&order=desc), that fits my """"security""""  concerns , looking for something that is currently been updated and that has lots of users , what you should actually do is build it yourself , or at least go to user's repo and get the dockerfile and check if all downloads are from a safe sources, we're not building it we'll use it directly from docker hub but check it's [dockerfile](https://github.com/crazy-max/docker-rtorrent-rutorrent/blob/master/Dockerfile).

This project shows how to [run this image](https://github.com/crazy-max/docker-rtorrent-rutorrent/tree/master#command-line) :
```
docker run -d --name rtorrent_rutorrent \
  --ulimit nproc=65535 \
  --ulimit nofile=32000:40000 \
  -p 6881:6881/udp \
  -p 8000:8000 \
  -p 8080:8080 \
  -p 9000:9000 \
  -p 50000:50000 \
  -v $(pwd)/data:/data \
  -v $(pwd)/downloads:/downloads \
  -v $(pwd)/passwd:/passwd \
  crazymax/rtorrent-rutorrent:latest

```
That can give us clues to build our pod and service yml files, let's do ports first:

```
#Pod:                      |   #Service:

ports:                     |     ports:
  - containerPort: 6881    |       - port: 6881
    name: dht              |         name: dht
  - containerPort: 8000    |         protocol: TCP
    name: xmlrpc           |         targetPort: 6881
  - containerPort: 8080    |       - port: 8000
    name: http             |         name: xmlrpc
  - containerPort: 9000    |         protocol: TCP
    name: webdav           |         targetPort: 8000
  - containerPort: 50000   |       - port: 8080
    name: rt-inc-port      |         name: http
                           |         protocol: TCP
                           |         targetPort: 8080
                           |         name: webdav
                           |         protocol: TCP
                           |         targetPort: 9000
                           |       - port: 50000
                           |         name: rt-inc-port
                           |         protocol: TCP
                           |         targetPort: 50000
```

For volumes k8s has some very interesting options for cloud services, high availability or able to get snapshots, etc, but we'll use most simple and straightforward called `hostPath` , so we just tell pod to use a host path which is the same path we mapped in docker compose check them side by side:

```
#Pod                            | #docker-compose,yml

spec:                           |  services:
  containers:                   |    server:
      volumeMounts:             |      volumes:
       - name: volv             |      - k3s-server:/var/lib/rancher/k3s
         mountPath: /data       |      # This is just so that we get the kubeconfig file out
       - name: volv             |      - .:/output
         mountPath: /downloads  |
       - name: volv             |  volumes:
         mountPath: /passwd     |    k3s-server: {}
                                |    k3s-agent: {}
volumes:                        |
   - name: volv                 |
     hostPath:                  |
       path: /output/rt-share   |
       type: DirectoryOrCreate  |
```

Pod will use `/output/rt-share/` folder and make it available for rutorrent container as `/{data,downloads,passwd}` which is same folder we been working on in our Linux host `./` visualize it like this:

```
Linux host | server-k3s container |    Pod    | rutorrent container
-------------------------------------------------------------------
   ./      |   /output            | /rt-share |    /data
           |                      |           |    /downloads
           |                      |           |    /passwd
-------------------------------------------------------------------
           |  Alpine’s container  |

```
Each host sees a different path but is same folder. Due our tutorial scenario we used volume type `hostPath` but probably you should use something else like `local` PersistentVolume , check documentation for [warnings in hostPath](https://kubernetes.io/docs/concepts/storage/volumes/#hostpathhttps://kubernetes.io/docs/concepts/storage/volumes/#hostpath).

`hostPath` requires that parent directory be present at the moment of volume creation so run:
```
mkdir -p rt-share/{data,downloads,passwd}

```

Those are our main changes, the rest can be taken from a pod and service template, pod needs a serviceaccount with privileges so we'll use `default`.

Let's check ingress file which is pretty basic:
```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: rutorrent-ingress
  annotations:
# we tell traefik that entry points is `web` and `websecure` meaning port :80 and :443 respectively
    traefik.ingress.kubernetes.io/router.entrypoints: web, websecure
spec:
  rules: # set a subdomain to respond and serve accordingly to protocol requested http or https
    - host: rutorrent.k3s.loc
      http:
        paths:
# rule "host:" will serve "/", we could have a different subdomain serving a different path like /user or /admin for same service
          - path: /
            pathType: Prefix
            backend:
              service:
# name is same as we set in rt-service.yml for metadata array
                name: rutorrent-service
                port:
                  number: 8080
```
So this is it!! we got all our required edits to make it work, of course you need more info and explanations than this but is enough to start with k8s, now you got a starting point to look for further information to run your projects.

Run your pod:
```
 kubectl apply -f conf-files/rutorrent/rt-Pod.yml -f conf-files/rutorrent/rt-service.yml -f conf-files/rutorrent/rt-ingress.yml

# wait a minute to finish installation and final step that is redirect your Linux host to that subdomain
```
Check that folders are now populated and accessible from out side your pod. so run `ls rt-share/data/` in your `Linux host` or `alpine`.

As you see k8s is capable to apply multiple files usually when you done testing and works as you want you can even put it in a single file separated at the end with `---` and k8s will used it as file separator

Use this trick to make it in a single command: (doesn't works on alpine Linux cause `-s` flag is not compiled in the installed `sed` version so use it directly on Linux host)

```
sed  -se '$a\\n---' rutorrent/{rt-Pod.yml,rt-service.yml,rt-ingress.yml}>conf-files/rutorrent/rt-all-in-1.yml

# this will "expand" files in curly brackets, meaning will add that path for each file for "sed" to use them
# then "sed" will append ("$a") at the end of each file a new line ("\n") and  "---" also
# output will redirect (">") to file rutorrent/rt-all-in-1.yml that does not exists in that folder so is created in place.
```
Rutorrent is installed<sup>* </sup> and accessible with a traefik rule that will forward requests to subdomain `rutorrent.k3s.loc` to rutorrent service, but we need to tell our Linux where is this subdomain with `/etc/hosts` file.

<sup> *this a reduced version of actual project go check repo if you want to use RuTorrent, has a bunch of configurable variables , as password, timezone, etc.  </sup>

## Local Domain

 Access all services with subdomain by adding this line redirecting subdomains to your `Linux host` IP , it works on other computers in same subnet but if you run a firewall in `Linux host` may block them, just figure it out what firewall you got and how to create access rules to allow external requests.

Add to `Linux host` /etc/hosts file: (edit as root user or run your editor with `sudo`)
```

<<your Linux host IP>>       k3s.loc k8s-dashb.k3s.loc grafana.k3s.loc traefik.k3s.loc rutorrent.k3s.loc

#e.g:
192.168.1.2      k3s.loc k8s-dashb.k3s.loc grafana.k3s.loc traefik.k3s.loc rutorrent.k3s.loc

#or run as root:
printf "\n\n#k8s local domain\n$(ip route get 8.8.8.8 | head -1 | awk '{print $7}')\t\tk3s.loc  k8s-dashb.k3s.loc  grafana.k3s.loc  traefik.k3s.loc  rutorrent.k3s.loc\n">>/etc/hosts
#\n is for new line, # is a comment. \t is a tab type space and we use a variable that executes command and output replace the variable and >> appends to file in path.
```
We only need to create all a ingress for all of our services, but we got `Kong-proxy` serving only port 443 with a tls cert and with our new ingress in traefik we will end up with 2 services requiring certs to be accepted by your browser, to avoid this set unsecured port 80 in `Kong-proxy` , do it with a `helm upgrade` and a values file, check first how is currently running to know what we are got before this update:

```
# view running configuration in a yml output:
kubectl -n kubernetes-dashboard get svc kubernetes-dashboard-kong-proxy -o yaml

#   shows you this config
#spec :
#... some stuff then
  ports:
    - name: kong-proxy-tls
      port: 443
      protocol: TCP
      targetPort: 8443

#we need also:
  - name: kong-proxy-tls
    port: 80
    protocol: TCP
    targetPort: 8000

#but just adding that will not work and I didn't try to figure it out why cause the idea
# to have a proxy to proxy (traefik <> kong) communication in a simple system makes no sense to me
# either traefik could do what kong does and vice-versa. but it's pointless for this simple tutorial.

# Run the update in a values file:
 helm upgrade kubernetes-dashboard   kubernetes-dashboard/kubernetes-dashboard  --namespace kubernetes-dashboard -f conf-files/k8s-dashbValues.yml
# check again running config with previous command
```
Now you are ready to create ingress for all your services.
Run `kubectl apply -f conf-files/all-ingress.yml` and test them in your browser:

http://k3s.loc:9000 <br/>
http://traefik.k3s.loc <br/>
https://traefik.k3s.loc <br/>

http://k3s.loc:30303 (we broke this with last helms update )  <br/>
http://k8s-dashb.k3s.loc (this was not enable on conf-files/all-ingress.yml) <br/>
https://k8s-dashb.k3s.loc <br/>

http://k3s.loc:30040 <br/>
http://grafana.k3s.loc <br/>
https://grafana.k3s.loc <br/>

http://rutorrent.k3s.loc <br/>
https://rutorrent.k3s.loc <br/>



Simple as that!! but! your PC, WiFi or router may change IP when reboots. so consider use a static IP if you plan to keep using k8s long term, if not just get used to the `printf` command that makes it more simple and avoids typos or the like.

## Security considerations and conclusion
This is it! you got a starting point for your local projects, or at least to look for more detailed information. Hope was easy and fun enough in spite of the simple explanations for commands and process.

Some may go a step further and use it for a DIY projects like hosting service at home , a NAS, DNS, home automation,etc. , there are lots of guides available but some lack the security considerations and shows you how to expose services over internet but do not teach how to do it properly and people could end up with a vulnerable and easy to hack system  by a simple bot that test for listen ports and known vulnerabilities.

Also take in consideration to backup data and a easy recovery of your system, or even availability if necessary, so don't make yourself dependent of a system that is hard to recover or even worse a system that depends on it self like hosting DNS or documentation that is not reachable when something fails cause is going to happen either by software like a incompatible update or a misconfiguration or hardware like your UPS fails or your networks is down, such many different scenarios that you have to take in consideration so start with basic and fun stuff before adventure to even cooler things like control your house with your phone, I personally recommend do it thru a self hosted VPN in a cloud provider to protect my home's IP a bit more, but there are some commercial relatively cheap solutions that helps you to start with your WAN projects.

Remember do your research when using public available projects either containers, github or helm repos, popularity or downloads don't make them safe.

  ##### reference links:
https://kubernetes.io/docs/home/ <br/>
https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/ <br/>
https://docs.k3s.io/ <br/>
https://github.com/k3s-io/k3s/tree/master  <br/>
https://doc.traefik.io/traefik/ <br/>
https://alpinelinux.org/ <br/>
https://hub.docker.com/r/alpine/k8s <br/>
https://github.com/prometheus-community/helm-charts/ <br/>
https://grafana.com/ <br/>
https://github.com/Novik/ruTorrent <br/>
https://wiki.archlinux.org/title/RTorrent/RuTorrent <br/>
https://github.com/crazy-max/docker-rtorrent-rutorrent/tree/master <br/>
<sub> *** any image, brand logo, brand name or registered trademark used belong to their respective registrars. </sub>
