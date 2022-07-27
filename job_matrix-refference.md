# pipeline_start

Always runs at the beginning of the job before all other steps

```
pipeline_start
  # required fields
  run: echo Starting new job
  # optional fields
  image: ubuntu:20.04
```
### run
contains shell script for execution

### image
Docker image url/name to execute this step in. Will run in new container

# pipeline_stop:
  
Always runs at the end of the job after all other steps

See [pipeline_start](#pipeline_start) for available parameters
