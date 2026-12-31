# sing-box-small

Minimal automated build repository for [SagerNet/sing-box](https://github.com/SagerNet/sing-box).

- Daily check against upstream latest stable release (`releases/latest`)
- Manual `workflow_dispatch` supports building any upstream tag (versions containing `-` are published as prereleases)
- Targets: `linux/amd64`, `linux/arm64`, `darwin/amd64`, `darwin/arm64` (`CGO_ENABLED=0`)
- Build tags are defined in [`BUILD_TAGS`](./BUILD_TAGS)
