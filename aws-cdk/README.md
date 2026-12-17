# AWS CDK

Imagens com o CLI do AWS CDK (`aws-cdk`), que a AWS não publica em imagem própria. A versão do CLI
fica fixa no `config.json` (`AWS_CDK_VERSION`); a tag leva a versão do CLI e a da linguagem.

| Pasta | Imagem | Base | Uso |
| --- | --- | --- | --- |
| `node/` | `paxtecnologia/aws-cdk-node:<cdk>-node<versão>` | `node:<versão>-trixie-slim` oficial | apps CDK em TypeScript/JavaScript |
| `python/` | `paxtecnologia/aws-cdk-python:<cdk>-python<versão>` | `python:<versão>-slim-trixie` oficial + Node.js da imagem oficial | apps CDK em Python |

Build local:

```bash
docker build --build-arg NODE_IMAGE=node:24-trixie-slim --build-arg AWS_CDK_VERSION=2.1151.0 \
  -t paxtecnologia/aws-cdk-node:2.1151.0-node24 aws-cdk/node
docker build --build-arg NODE_IMAGE=node:24-trixie-slim --build-arg PYTHON_IMAGE=python:3.13-slim-trixie \
  --build-arg AWS_CDK_VERSION=2.1151.0 -t paxtecnologia/aws-cdk-python:2.1151.0-python3.13 aws-cdk/python
```

Usadas pelos steps de AWS CDK da shared lib do Jenkins (`DeploymentAwsCdkTypescript` e
`DeploymentAwsCdkPython`).
