# Product roadmap

While initial Keel releases focused on building a pluggable framework for triggers and providers - further releases will focus on production readiness, additional trigger and provider support and getting in pretty much any reasonable features.

## 0.1.0
- [x] Kubernetes provider 
- [x] Semver version parsing
- [x] Automated Google PUBSUB & Google Cloud Registry integration and configuration

## 0.2.0
- [x] Docker registry webhooks support
- [x] Keel webhooks support

## 0.3.0 
- [x] Docker registry polling support
- [x] Customizable polling schedule for each deployment
- [x] Docker registry trigger event on digest change
- [x] Dedicated image name parsing library
- [x] Switch semver parsing library to github.com/Masterminds/semver (better parsing)
- [x] New `force` policy to always update 
- [x] Auto-convert `latest` deployments to semver style if an event with proper version is received
- [x] Force Kubernetes to pull image if the tag is the same

## 0.4.x

- [x] Pre-deployment hooks (ability to specify endpoints to call before deployment and act based on response)
- [x] Post-deployment hooks (ability to specify endpoints to call after deployment is updated)
- [x] Helm provider design
- [x] Helm provider implementation
- [x] Quay integration

## 0.5.X

- [x] Support authenticated Docker registries when polling
- [x] AWS ECR registry integration
- [ ] ...

## 1.0.0

- [ ] Reduce logging
- [ ] Automated testing against live k8s environment

## 1.0.X

- [ ] Plugin framework
- [ ] Customisable version parsing 
