# AWS CDK CLI (aws-cdk) on the official Node.js image, for CDK apps in TypeScript/JavaScript.
# The AWS does not publish an image with the CDK CLI; the CLI version is fixed by AWS_CDK_VERSION.
ARG NODE_IMAGE

FROM ${NODE_IMAGE}
ARG AWS_CDK_VERSION
ARG TAG

RUN npm install --global "aws-cdk@${AWS_CDK_VERSION}" \
    && npm cache clean --force \
    && cdk --version

RUN echo $TAG
