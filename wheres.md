When I go `docker service ps SERVICE_ID`, **BOOM!!**

```
ID                  NAME               IMAGE              NODE                        DESIRED STATE       CURRENT STATE                ERROR                              PORTS
q3vdj564aiom        my-service.1       my-image:v2.4.27   sladmin-76                  Running             Running about an hour ago
c29q0wwzmpd2         \_ my-service.1   my-image:v2.4.27   sladmin-76                  Shutdown            Failed about an hour ago     "task: non-zero exit (1)"
rssrp5h1tsiq         \_ my-service.1   my-image:v2.4.27   sladmin-76                  Shutdown            Failed about an hour ago     "task: non-zero exit (143)"
tlucfx1dcmr6         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
h6astc0sn7ix         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
4rwuv3ncmjg8         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
xwhp1j4xdbrp         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
ysmre9p4gx34         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
dap2xfj410sx         \_ my-service.1   my-image:v2.4.27   swarm-worker-97             Shutdown            Failed about an hour ago     "task: non-zero exit (143)"
bnx4qmnpwvdw         \_ my-service.1   my-image:v2.4.27   sladmin-76                  Shutdown            Failed about an hour ago     "task: non-zero exit (143)"
cs016aiimkc1         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
nypi6dkqi87p         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
djtvtre6vcer         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
uhnyus6iwhz9         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
qpbjc82wndw0         \_ my-service.1   my-image:v2.4.27   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
dvh5mfidyhc5         \_ my-service.1   my-image:v2.4.26   swarm-worker-97             Shutdown            Shutdown about an hour ago
jczh4b8wqmo1         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
39ia3zpqgrwr         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
i7w4ok6ng0wq         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
ky43t7yutkge         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
vn0vdcwg5uxh         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected about an hour ago   "subnet sandbox join failed fo…"
ork3k94wojlb         \_ my-service.1   my-image:v2.4.26   swarm-worker-97             Shutdown            Shutdown about an hour ago
8duitv8be2e1         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected 4 days ago          "subnet sandbox join failed fo…"
usmrqtmv2xuc         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected 4 days ago          "subnet sandbox join failed fo…"
ijhrowczsek6         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected 4 days ago          "subnet sandbox join failed fo…"
tivttl57gol2         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected 4 days ago          "subnet sandbox join failed fo…"
7v2kfv8keiia         \_ my-service.1   my-image:v2.4.26   sleader74                   Shutdown            Rejected 4 days ago          "subnet sandbox join failed fo…"
qvcvx0xl6067         \_ my-service.1   my-image:v2.4.25   sladmin-76                  Shutdown            Shutdown 4 days ago
26nz1409eypd         \_ my-service.1   my-image:v2.4.25   sleader74                   Shutdown            Rejected 5 days ago          "subnet sandbox join failed fo…"
yf57xo018a72         \_ my-service.1   my-image:v2.4.25   sleader74                   Shutdown            Rejected 5 days ago          "subnet sandbox join failed fo…"
bnvzrusrhqeq         \_ my-service.1   my-image:v2.4.25   sleader74                   Shutdown            Rejected 5 days ago          "subnet sandbox join failed fo…"
qka1mkhm7154         \_ my-service.1   my-image:v2.4.25   sleader74                   Shutdown            Rejected 5 days ago          "subnet sandbox join failed fo…"
-- More --
```

Too many information here! Most of the time I just need to find out where the *running* container is! but what really troubles me is the running containers are not always show on the very top when replicas > 1!!

So this is what `docker wheres` will help you there:

```
$ docker wheres rzp19866k1aq
ID                        NAME          IMAGE            NODE        DESIRED STATE CURRENT STATE             ERROR PORTS
q3vdj564aiom8ivp93cdveft0 my-service.1  my-image:v2.4.27 sladmin-76  Running       Running about an hour ago
```

Simple & clean output!

Run `dockerctl wheres --help` for more information and usage example.