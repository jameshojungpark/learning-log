# My understanding of Docker

Docker is a platform that isolates programs and their data.

Normally, a computer can only have single version of software for each individual program. Let's say that the server requires to two systems and each system requires different version of python: system A (python 2.7) and system B (python 3.11). If a server's python version is set to 2.7 system B won't work, and the other way around. With the isolation, programs can be run on different/conflicting version of software.

Also, each isolated program behave consistenlty regardless of its environment it runs in.

The isolation can be done with container which run on top of docker engine. To create a container, we need a blueprint called image. The image is a set of instruction on how to structure the container. We use different images for the type of software we want to isolate.
