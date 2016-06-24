## Packaging

### Debian

To create a Debian package, you need the docker-sts-agent-build-deb-x64 docker container. Build it with:

  docker build --no-cache -t docker-sts-agent-build-deb-x64 .

This requires you have an `stsbuild_rsa` key with access to the stackvista github repo's in the current directory. 

Once you have docker-sts-agent-build-deb-x64, you can use it to build for example the 'withConnBeat' branch of the agent (replace local paths with paths valid on your machine):

  docker run -e OMNIBUS_SOFTWARE_BRANCH=master -e OMNIBUS_BRANCH=withConnBeat -e AGENT_BRANCH=withConnBeat -e PROJECT_DIR=sts-agent-omnibus -v /home/aengelen/pkg:/sts-agent-omnibus/pkg -v /home/aengelen/cache:/var/cache/omnibus -v /home/aengelen/sts-build-keys:/sts-build-keys docker-sts-agent-build-deb-x64

This currently always builds a '0.0.0' version of the package.