# Pipeline Fundamentals

This document is an exploration of moving towards a generic container based pipeline.

This design is __heavily__ influenced by (and in many places copy/pasted from) the open source [drone.io](https://drone.io/) project

- [http://docs.drone.io/](http://docs.drone.io/)
- [https://github.com/drone/drone](https://github.com/drone/drone)

Note that although the configuration is based on drone, we intend to continue to build on Jenkins using the existing pipeline code as a base.

## Goals

- self-onboarding
  - good documentation and examples
    - self-documenting config
  - easy to reason about
- easy to test in isolation
- able to extend without modifying core pipeline code
  - multiple people / groups can extend
  - new deployment options
- not too tied to jenkins?...

# Pipeline

A pipeline is a list of steps to build, test, and deploy code.

Each step is self contained and implemented as a container.  The pipeline workflow is reponsible for executing each step, but does not need to understand the step internals.

If a step returns a non-zero exit code, the pipeline aborts and returns a failure status.

All steps share the same workspace, but otherwise are not connected.

## Logic Separation

![Container Separation Diagram](images/pipeline_separation.png)

All of the stage logic for building, testing, deploying, etc. will be moved out of the pipeline and into containers.

The pipeline is just a generic container execution engine.  The pipeline has no expectation of which steps are present or what they are named.  The pipeline will be the only component that interfaces with jenkins (to schedule stage execution).

Each individual stage container will have no interface with jenkins or other steps.  They will share a workspace, but otherwise there is no communication between these components.  We may add a mechanism for sharing state in the future (see below), but in general each step is a generic container step.

When adding new types of builds, deployments, or other steps (e.g. copying config from DUDE to SCCS), all of the logic will be implemented in containers.  The existing pipeline code won't need to be updated.


## Example pipeline config


*Note, this specifically calls out some configuration we could continue to provide standard conventions and defaults for (see below).*

```yaml
pipeline:
  appName: open-source-poet
  appVersion:
    master: 2.4.2
    feature/jdk_add_tmorootca: jdk_rootca.2.4.1
  environment:
    # user specific environment variables to pass to all steps
    # also available in pipeline config
    # none of these names are special or understood by the pipeline
    # they can reference the standard environment variables (see below)
    IMAGE_NAME: ${PIPELINE_APP_NAME}/${FULL_BRANCH_NAME_WITHOUT_FORWARD_SLASH}
    BUILD_TAG: ${PIPELINE_APP_VERSION}.${PIPELINE_BUILD_NUMBER}
    BUILD_CONTAINERS: registry.hub.docker.com/library

  steps:
    - name: jar build
      image: ${BUILD_CONTAINERS}/maven:3.6.1-jdk-12
      commands:
        - mvn -s /apps/tools/.m2/settings.xml clean package

    - name: docker image build
      image: ${BUILD_CONTAINERS}/docker
      commands:
        - docker build -t ${IMAGE_NAME} .

    - name: docker image test
      image: ${BUILD_CONTAINERS}/docker-compose
      commands:
        - cd src/test/docker
        - chmod +x run-tests.sh
        - ENABLE_JENKINS_WORKAROUNDS=1 ./run-tests.sh ${IMAGE_NAME}

    - name: docker image publish
      image: ${BUILD_CONTAINERS}/docker
      environment:
        repo: ${IMAGE_NAME}
        tags:
          - latest
          - ${BUILD_TAG}
        registries:
          - registry: registry.hub.docker.com/library
            cred: docker_registry
          - registry: registry.hub.docker.com/library
            registryPath: scc-docker-release-local
            cred: svc_scc_prd_cicd

    - name: slack
      image: ${BUILD_CONTAINERS}/slack
      environment:
        CHANNEL: sccs_dev
      when:
        # by default steps will only execute while `PIPELINE_STATUS` is `success`, but we
        # can override
        status: [ success, failure ]
```

## Conventions, standardization and defaults

Note that above example specifically calls out configuration elements that are performed automatically and standardized by convention in the current pipeline (e.g. passing in the image name and tags explicitly to the docker build and publish steps).

We can still continue to standardize on these conventions and provide them as defaults.

Since there's nothing special about the build steps, and we can provide any container, we can still build these defaults into a specific container.

For example, in the `jenkins/build-container/docker` container, we could default both image name and list of tags to our current defaults.

Reducing the above example to:

```yaml
- name: docker image publish
  image: ${BUILD_CONTAINERS}/docker
  environment:
    REGISTRIES:
      ...
```


i.e. remove/default the `repo` to `${PIPELINE_APP_NAME}/${FULL_BRANCH_NAME_WITHOUT_FORWARD_SLASH}` and remove/default the `tags` to `latest, ${PIPELINE_APP_VERSION}.${PIPELINE_BUILD_NUMBER}`

*Note that there's still nothing special about this step or container, it's just defaulting config based on env variables*

## Steps

As mentioned, each step is just a container with configuration.

Drone makes a differention between a "build step" and a "plugin", in that "build steps" require a command or list of commands, but plugins do not (they have an explicit entrypoint defined).

I'm not sure we necessarily need to make the same distinction, but for the purpose of this document we will continue to use their terminalogy.


### Build Steps

As mentioned, build steps are just containers and a list of arbitrary commands to execute.  The commands are executed using the workspace as the working directory

```yaml
pipeline:
  steps:
    - name: build
      image: maven:3.5-jdk-8
      commands:
        # just separated for an example
        - mvn compile
        - mvn test
```

The above commands are converted to a simple shell script. The commands in the above example are roughly converted to the below script:

```shell
#!/bin/sh
set -e

mvn compile
mvn test
```

*TODO: can we also `set -u`, `set -o pipefail` ?*

The above shell script is then executed as the docker entrypoint. The below docker command is an (incomplete) example of how the script is executed:

```
docker run --entrypoint=build.sh maven:3.5-jdk-8
```



### Plugins

Plugins are arbitrary docker containers that perform tasks in a pipeline.  Plugins can be used to deploy code, publish artifacts, send notifications, etc.  See the [drone plugin marketplace](http://plugins.drone.io/) for more plugin examples.

Example slack notification plugin:

```yaml
pipeline:
  steps:
    - name: notify
      image: plugins/slack
      environment:
        ROOM: sccs_dev
```

#### Plugin Configuration


In addition to the standard build environment variables, plugins can be configured by adding a `environment` section to the step, with arbitrary plugin-specific configuration.  These elements will be passed on to the plugin via environment variables after being capitalized.

Note that each value will be JSON serialized.  This means that simple scalar values will be passed as is, lists and objects will be passed as JSON.  Also note that multi-line YAML literals are also allowed (will be passed with included line breaks).

*Note: unlike drone, we will _not_ prefix with `PLUGIN_`, or have special handling of scalar lists*


Example:

```yaml
pipeline:
  steps:
    - name: my step
      image: plugins/my_step
      environment:
        GREETING: hello
        LIST:
          - one
          - two
          - three
        MAP:
          a: x
          b: y
          c: z
        LIST_OF_OBJS:
          - name: "a"
            value: 5
          - name: "b"
            value: 6
        BODY: |
          Hello World!
          Something else
          Another thing
```

The plugin environment would contain

```yaml
GREETING=hello
MAP={“a”: “1”, “b”:”2”}
LIST=["one","two","three"]
LIST_OF_OBJS=[{"a": 5}, {"b":6}]
BODY=Hello World
Something else
Another thing
```

#### Example Bash Plugin

No assumptions are made or required about plugin implementation.

This example section is mostly copied from drone's [Example Bash Plugin](http://docs.drone.io/creating-custom-plugins-bash/). It's included to show that plugins can be simple (just call a program or script) and don't need pipeline dependencies.


This provides a brief tutorial for creating a webhook plugin, using simple shell scripting, to make an http requests during the build pipeline. The below example demonstrates how we might configure a webhook plugin in the yaml file:

```yaml
pipeline:
  steps:
    - name: webhook
      image: foo/webhook
      environment:
        URL: http://foo.com
        METHOD: post
        BODY: |
          Hello world
```

Create a simple shell script that invokes curl using the Yaml configuration parameters, which are passed to the script as environment variables.

```shell
#!/bin/sh

curl \
  -X ${METHOD} \
  -d ${BODY} \
  ${URL}
```

Create a Dockerfile that adds your shell script to the image, and configures the image to execute your shell script as the main entrypoint.

```shell
FROM alpine
ADD script.sh /bin/
RUN chmod +x /bin/script.sh
RUN apk -Uuv add curl ca-certificates
ENTRYPOINT /bin/script.sh
```

Build and publish your plugin to the Docker registry.

```shell
docker build -t foo/webhook .
docker push foo/webhook
```


### Conditional execution

We can use the same syntax as drone for conditions based on branch, event, status, implemented as needed.

E.g.

```yaml
when:
  status: [ failure, success ]
```

```yaml
when:
  branch: master
```

```yaml
when:
  event: [push, pull_request, tag]
```

See [http://docs.drone.io/step-conditions/](http://docs.drone.io/step-conditions/).


We may want to also support conditional execution based on environment variables, to support things like conditional deployment, or conditional config pushes.

```yaml
when:
  environment:
    DEPLOY_CONFIG: true
```









# Standard Environment Variables

The following environment variables will be available to all build steps:

- `PIPELINE_APP_NAME` (e.g. `sccs-on-prem`, defined in `pipeline.global.appName`)
- `PIPELINE_APP_VERSION`
- `PIPELINE_BRANCH` (e.g. `feature/some_new_thing`)
- `PIPELINE_BUILD_NUMBER`
- `PIPELINE_BUILD_USER`
- `PIPELINE_BUILD_STARTED` (e.g. `1540921781`)
- `PIPELINE_STATUS` (`SUCCESS` or `FAILURE`)
- `PIPELINE_BUILD_EVENT` (`push`, `pull_request`, `tag`, `deployment`)
- `PIPELINE_RUN_DISPLAY_URL`
- `PIPELINE_GIT_URL` (e.g. ``).
- `PIPELINE_COMMIT` (git commit hash, e.g. `e27e4667a5a11145bb4eac9dd44db18dc793de3f`)
- `PIPELINE_COMMIT_SHA` (same as `$PIPELINE_COMMIT`)
- `PIPELINE_COMMIT_BRANCH` (same as `$PIPELINE_BRANCH`).
- `PIPELINE_COMMIT_AUTHOR` (git commit author, e.g. `larry`)
- `PIPELINE_COMMIT_MESSAGE` (git commit message, e.g. `Updated readme.md`)
- `PIPELINE_REMOTE_URL`
- `PIPELINE_WORKSPACE`

We can continue to add to this list.  All environment variables should be namespaced with `PIPELINE_`.

# "Standard" containers/plugins

As mentioned, there's nothing special about build steps or plugins.  Any user could use any arbitrary image in their pipeline.

It still makes sense for us to provide containers for common uses.

TODO: need to flesh this out with images, descriptions, example uses

## Build

### jenkins/build-container/maven
### jenkins/build-container/docker
### jenkins/build-container/docker-compose

## Publishing

### jenkins/build-container/docker
### jenkins/build-container/artifactory

## Deployment

### jenkins/build-container/conducktor
### jenkins/build-container/conducktor-helm

## Notification

### jenkins/build-container/slack




# Workspace

Each step is executed using a shared docker volume.

For the first revision, this will be the only shared state between steps.  See *Sharing Data* below, for more.

## Sharing data via the workspace

Besides sharing the source and any artifacts between steps, we can utilize the workspace for ad-hoc data sharing between plugins.

E.g. if we needed to dynamically generate a list of tags for a docker image, we could do something like:

```yaml
pipeline:
  steps:
    - name: generate tag list
      image: ubuntu:14.04
      commands:
        - echo -e "1.0\n1.1\n1.2\n" > .tags
    - name: publish docker image
      image: build-containers/docker
      tag-input-file: .tags
```

I.e. allow the step/plugin to take input via file, and generate the config file in a previous step.  Obviously this requires some coordination between the steps.

We can pursue more formalized/generic mechanisms for sharing data (see below in *Future Work*), but I believe we can push this out.

# Secrets/Credentials

*Note: this section is a bit rough and could use improvement/feedback/suggestions*.

Credentials will be provided to containers via environment variables.

We will want to support:

- jenkins credentials
- vault credentials
- SCCS config/credentials

*Should we also support pulling arbitrary config from SCCS?*

Eventually for AWS, we may want to support AWS Systems Manager Parameter Store, AWS Secrets Manager.

## Secrets bootstrapping

To connect to Vault or SCCS, you will need Vault or SCCS credentials.

The most straightforward way seems to be to keep those credentials in jenkins.  Alternatively, we could come up with a private/public key or shared secret encryption scheme, but then those keys would need to be in jenkins.

If we store the SCCS or Vault passwords in the jenkins credential store, then that's just one managed secret per team.  The team can then manage their own secrets in vault or SCCS.

More generally, we could say that we allow multiple secrets providers and that there's an initialization order such that later secrets providers can use previously provided secrets to bootstrap.


## Providing secrets

As mentioned, we will have multiple implementations.

We could implement these as docker images... I wonder if we should implement them as "internal" plugins to start? i.e. groovy/java code that follows an interface?

```yaml
secrets:
  providers:
    - name: jenkins
      ...
    - name: vault
      environment:
        user: ...
        ...
      secrets:
        - source: my/vault/path/docker_username
          target: DOCKER_USERNAME
        - source: my/vault/path/slack_bot_token
          target: SLACK_TOKEN
    - name: sccs
      environment:
        application: ...
        profile: ...
        ...
    - name: sccs_prod
      environment:
        application: ...
        profile: prod
        ...
```

We may also want to allow multiple instances with different configs? (i.e. two SCCS data sources)?

## Using secrets

```yaml
  steps:
    - name: notify
      image: plugins/slack
      environment:
        room: sccs_dev
      secrets: [ SLACK_TOKEN, ... ]
```

```yaml
  steps:
    - name: notify
      image: plugins/slack
      environment:
        room: sccs_dev
      secrets:
        - source: SLACK_PROD_TOKEN
          target: SLACK_TOKEN
```
## Docker registry credentials for build/plugin image pulls

For providing secrets to each stage, we will use the mechanism above.

For pulling the step/plugin images to run each stage, do we need a way to provide credentials to those repos? Or will jenkins have them?  We may want to have a more global credential mechanism?...

## Restricting secrets?

- Jenkins provides a mechanism to restrict its secrets to user/job
  - Do we want to do that for external secrets?
    - Would it just be a config thing? How else would we enforce?
- Do we want to be able to restrict secrets for certain events?
  - E.g. a malicious PR could expose secrets
    - e.g. a new script that adds echo $MY_SECRET
      - probably not a big deal for internal use cases?

# Appendix

## "Real World" Examples

### DUDE API/SCCS Integration

Last week we discussed adding logic to conditionally retrieve config from DUDE and publish to SCCS as part of a pipeline run.

This would fit nicely into this design.  It could be implemented purely in a container, without affecting the existing pipeline or deploys.  Further, if there was an existing DUDE/SCCS export/import tool, it could be pacakaged in a container and potentially used as-is, without having to be re-implemented in groovy/jenkins.

### conducktor/helm deploy

The logic would be added to a new container.  The nice part is that it would not affect the existing pipeline logic, config format, etc.
