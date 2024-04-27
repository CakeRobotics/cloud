|Service Name        |Development            |Arc Summary                                      |
|--------------------|-----------------------|-------------------------------------------------|
|Apps (Deprecated)   |Internal               |Node-Express HTTP Service                        |
|Apps-DB (Deprecated)|External (Postgres)    |Postgres DB                                      |
|Auth                |Internal               |Node-Express HTTP Service                        |
|Auth-DB             |External (Postgres)    |Postgres DB                                      |
|Auth-UI             |Internal               |Static React Website                             |
|CI                  |External (Jenkins)     |Docker-in-docker container + stateful Java app   |
|core/crl            |Internal + Community   |Python Library                                   |
|core/sim            |Internal + Community   |Dockerized Gazebo Web Image                      |
|DC deploy utility   |Internal               |Bare Metal Flask app (Gunicorn behind nginx)     |
|Dev Docker Registry |External (Docker)      |Single-container, stateful Go app                |
|Dev SSO             |External (Keycloak)    |Java app + Postgres DB                           |
|Devices             |Internal               |Node-Express HTTP + SocketIO Service             |
|Devices-DB          |External (MongoDB)     |Mongo DB                                         |
|Homepage            |Internal               |Static React Website                             |
|Mail Server         |External (Mailu)       |Multi-container mail tools (No web UI)           |
|Main Domain         |External (IranServer)  |Main Domain                                      |
|MRPP-Front          |Internal               |Vue app visualizing MRPP solution (Research tool)|
|Name Server         |External (AC)          |Name Server                                      |
|Oauth2-proxy        |External (oauth2-proxy)|Single-container, stateless Go app               |
|Optimized Registry  |External (Docker)      |Local docker registery on simulation cluster     |
|Org Docs            |Internal               |Tex files + metadata yaml's                      |
|Org Docs Engine     |Internal               |Python script                                    |
|Panel               |Internal               |Static React Website                             |
|Private Docs Hub    |Internal               |Handwritten HTML                                 |
|Private Git Server  |External (Gitea)       |Single-container Go app                          |
|Projects            |Internal               |Node-Express HTTP Service                        |
|Projects-DB         |External (MongoDB)     |Mongo DB                                         |
|Sim                 |Internal               |Node-Express Async HTTP Service                  |
|Sim Cluster         |External (AC)          |Openshift container platform app (name: test-1)  |
|Sim-DB              |External (MongoDB)     |Mongo DB                                         |
|SSL Certificates    |External (Certbot)     |CLI tool with cronjobs                           |
|Templated-DB        |External (MongoDB)     |Mongo DB                                         |
|Templates           |Internal               |Node-Express HTTP Service                        |
