## Manual
Download the latest [release](https://github.com/null511/MC-PBR-Pipeline/releases). For best results, add to your system PATH variable.

## Chocolatey
TODO

## Docker
Leveraging docker provides the simplest usage when available. It can ensure the latest version is always used, as well as support automated CI/CD workflows. The example below binds the current working directory as `/content` on the host and performs publishing. The final compressed file is saved to the same working directory as `PBR-x128.zip`. Please use the [Docker-Hub Image](https://hub.docker.com/repository/docker/null511/mcpbrp) as the GitHub Package is no longer updated.

```bash
# publish.sh
docker run --name mcpbrp --rm --mount src="$(pwd)",target="/content,type=bind" null511/mcpbrp:latest \
    publish -p "//content/src/pack.properties" -d "//content/PBR-x128.zip" -z
```
