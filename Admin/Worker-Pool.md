
Starting with Build 0.7.0, the infrastructure for executing Bitnobi Workflows has been revised.
Now there is a pool of "worker" containers created at Bitnobi startup. 
The workflow server queues Bitnobi user requests to run a workflow.
A worker fetches the next workflow execution request from the queue, executes it, then fetches (or waits) the next one. 

By default 5 workers are started, but additional workers can be started to increase workflow capacity.

This worker pool model provides a simple mechanism to limit resource use by workflow execution and prevent system overload.

### Adjusting the Number of Workers
The `~/ra-bitnobi/docker-compose-bitnobi.yml` file controls the configuration of all the
docker containers created during Bitnobi startup. 
The number of worker containers can be adjusted by editing this file, 
then stopping and restarting Bitnobi.
Go to the section `workers:` and you will see something like:
```
  worker:
    depends_on:
      - mongodb
      - redis-db
      - backend
    image: ra-bitnobi-backend
    command: /home/Bitnobi-V1/startWorker.sh worker
    deploy:
      mode: replicated
      replicas: 5
    restart: always

```
The number to the right of `replicas:` specifies the number of worker containers to start.

### Queued Workflow Status
Once the user submits a workflow for execution, as long as there is an idle worker, the workflow will start
executing immediately and go to `Local workflow in progress` status.
However if all the workers are busy, then the workflow will go into `Queued for execution` status
until one worker completes a workflow execution.

### How many Workers to Start?
If you have a lot of users with workflows that run a long time (e.g. an hour or more) then you may want
to start up more workers.
For example if there are typically 20 users running workflows simulateously, then you might
want to start 20 to 40 workers to minimize the chance of getting `Queued for execution`.
If your workflows are fairly short then you can start fewer workers.

When a worker container is idle, it consumes negligible CPU and about 70 MB of RAM 
so the overhead of starting extra workers is fairly small.  