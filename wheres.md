When I go `docker service ps SERVICE_ID`, **BOOM!!**

```
ID                  NAME               IMAGE             NODE                        DESIRED STATE       CURRENT STATE           ERROR                              PORTS
7htbdlehhi92        my-service.1       my-image:v2.5.1   sladmin-91                  Running             Running 10 days ago
n5lsg4db83hz         \_ my-service.1   my-image:v2.5.1   sleader74                   Shutdown            Shutdown 11 days ago
1p3m8x7w9wad         \_ my-service.1   my-image:v2.5.1   sleader74                   Shutdown            Shutdown 11 days ago
g38jgirmzewz         \_ my-service.1   my-image:v2.5.1   sleader74                   Shutdown            Shutdown 12 days ago
xfkmq8zkqjtw         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Shutdown 11 days ago
em55x7tfa4ni         \_ my-service.1   my-image:v2.5.1   xdu507kmi6o7j80zd098a9pzf   Shutdown            Shutdown 13 days ago
jtcjc92xn5m5         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Shutdown 11 days ago
lxayfutsbvgt         \_ my-service.1   my-image:v2.5.1   swarm-worker-95             Shutdown            Shutdown 11 days ago
8o2jtkamnpvj         \_ my-service.1   my-image:v2.5.1   swarm-worker-95             Shutdown            Failed 11 days ago      "task: non-zero exit (1)"
rs8gaxnnbsx6         \_ my-service.1   my-image:v2.5.1   swarm-worker-95             Shutdown            Failed 11 days ago      "task: non-zero exit (1)"
owi3e00se6h8         \_ my-service.1   my-image:v2.5.1   swarm-worker-95             Shutdown            Failed 11 days ago      "task: non-zero exit (1)"
mhgpp8o16w56         \_ my-service.1   my-image:v2.5.1   swarm-worker-95             Shutdown            Failed 7 weeks ago      "No such container: jasmine-52…"
4bka793avhak         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Shutdown 7 weeks ago
v8915j4fzk0t         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
x243x57kgf3a         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
13eqi3o165sh         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
xex8rp4r5xbh         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
c3s21t95e5uc         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
ssd3om67vztu         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
dxhiyr21eno8         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
ztpk3mijdfdi         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
uzu82mgbf0kj         \_ my-service.1   my-image:v2.5.1   sleader74                   Shutdown            Failed 7 weeks ago      "task: non-zero exit (1)"
6fjzjyncbiu0         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Shutdown 7 weeks ago
5m4rjtls6cpd         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
57k0pwb5zzme         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
gpnux2odaw80         \_ my-service.1   my-image:v2.5.1   sladmin-92                  Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
6niztsztn6ky         \_ my-service.1   my-image:v2.5.1   swarm-worker-97             Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
wvh9af12enac         \_ my-service.1   my-image:v2.5.1   swarm-worker-95             Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
50ckek1td8xr         \_ my-service.1   my-image:v2.5.1   swarm-worker-97             Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
kc6c5ll1v1m8         \_ my-service.1   my-image:v2.5.1   swarm-worker-97             Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
iaknhyzdeaq5         \_ my-service.1   my-image:v2.5.1   swarm-worker-97             Shutdown            Rejected 7 weeks ago    "No such image: hub.softleader…"
--MORE--
```

Too many information here! Most of the time I just need to find out where the *running* container is! but what really troubles me is the running containers are not always show on the very top when replicas > 1!!

So this is what `docker wheres` will help you there:

```
$ docker wheres 167w8hmao1xc
ID: 7htbdlehhi928ekyds9f63whi
Name: my-service.1
Image: my-image:v2.5.1
Node: sladmin-91
DesiredState: Running
CurrentState: Running 10 days ago
Error: ""
Ports: ""
ID: yxms1el57xc2eltq17jf8gmkf
Name: my-service-54350-svc_uw-rpc.2
Image: my-image:v2.5.1
Node: sladmin-91
DesiredState: Running
CurrentState: Running 10 days ago
Error: ""
Ports: ""
```

Simple & clean output!

Passing `--output` to specify output format, choose one of `json` (default), `yaml`, `wide`, e.g.

```
$ docker wheres 167w8hmao1xc -o wide
ID                        NAME          IMAGE            NODE            DESIRED STATE CURRENT STATE       ERROR PORTS
7htbdlehhi928ekyds9f63whi my-service.1  my-image:v2.5.1  sladmin-91      Running       Running 10 days ago
yxms1el57xc2eltq17jf8gmkf my-service.2  my-image:v2.5.1  swarm-worker-97 Running       Running 10 days ago
```

Run `dockerctl wheres --help` for more information and usage example.