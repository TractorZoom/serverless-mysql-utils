# @tractorzoom/serverless-mysql-utils

Wrapper around serverless-mysql implementing standardized error handling and automatic retries

[![Commitizen friendly](https://img.shields.io/badge/commitizen-friendly-brightgreen.svg)](http://commitizen.github.io/cz-cli/) [![jest](https://jestjs.io/img/jest-badge.svg)](https://github.com/facebook/jest) [![Prettier](https://img.shields.io/badge/code_style-prettier-ff69b4.svg?style=flat-square)](https://github.com/prettier/prettier) [![Renovate enabled](https://img.shields.io/badge/renovate-enabled-brightgreen.svg)](https://renovatebot.com/) [![semantic-release](https://img.shields.io/badge/%20%20%F0%9F%93%A6%F0%9F%9A%80-semantic--release-e10079.svg)](https://github.com/semantic-release/semantic-release)

![pull_request_verify](https://github.com/TractorZoom/serverless-mysql-utils/workflows/pull_request_verify/badge.svg) ![publish](https://github.com/TractorZoom/serverless-mysql-utils/workflows/publish/badge.svg)

## Available Methods

##### Method: `executeQuery(queryString)`

| parameter | type   | description                     |
| --------- | ------ | ------------------------------- |
| query     | string | sql query string to be executed |

## How do I use? :thinking:

##### Installation:

```bash
npm i @tractorzoom/serverless-mysql-utils
```

##### Usage:

The following environment variables must be set or a config object must be passed as a second arg to `executeQuery` to make the connection with mysql:

| variable | type   | description                                        |
| -------- | ------ | -------------------------------------------------- |
| database | string | mame of the database to use for this connection    |
| host     | string | the hostname of the database you are connecting to |
| user     | string | the mysql user to authenticate as                  |
| password | string | the password of that mysql user                    |

```js
import dbConfig from './config';
import { executeQuery } from '@tractorzoom/serverless-mysql-utils';

export const getItems = async () => {
    const queryString = `SELECT * FROM MyTable WHERE id = "some-guid"`;

    const response = await executeQuery(queryString, dbConfig);

    if (response.error) {
        return [];
    }

    return response;
};
```

##### Connections without TLS

The library uses TLS unless you set `ssl` to another value, such as `null`. Without TLS, a `caching_sha2_password` server can ask for full authentication. In that case, set `serverPublicKey` in the config object to the trusted RSA public key of the server.
