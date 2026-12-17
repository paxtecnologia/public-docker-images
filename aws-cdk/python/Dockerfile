# AWS CDK CLI (aws-cdk) on the official Python image, for CDK apps in Python.
# The CDK CLI is a Node.js program: Node.js is copied from the official Node.js image (same Debian
# release as the Python image, so the same glibc). The AWS does not publish an image with the CDK
# CLI; the CLI version is fixed by AWS_CDK_VERSION.
ARG NODE_IMAGE
ARG PYTHON_IMAGE

FROM ${NODE_IMAGE} AS node

FROM ${PYTHON_IMAGE}
ARG AWS_CDK_VERSION
ARG TAG

COPY --from=node /usr/local/bin/node /usr/local/bin/node
COPY --from=node /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/npm

RUN ln -s ../lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
    && ln -s ../lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
    && node --version \
    && npm install --global "aws-cdk@${AWS_CDK_VERSION}" \
    && npm cache clean --force \
    && cdk --version

RUN echo $TAG
