# Form Builder
### A highly-customizable, React-based, [JSON Schema](https://json-schema.org/) compliant form builder, empowered by [JSON Forms](https://jsonforms.io/).
[![Lerna](https://img.shields.io/badge/manage_with-Lerna-222222.svg)](https://github.com/lerna/lerna/)
[![Built with TypeScript](https://img.shields.io/badge/built_with-TypeScript-007acc.svg?logo=typescript)](https://www.typescriptlang.org/)
[![Yarn](https://img.shields.io/badge/Yarn-1-25799f.svg?logo=Yarn)](https://yarnpkg.com/)
[![Code Style](https://img.shields.io/badge/code_style-ESLint-5b5be0.svg?logo=eslint)](https://eslint.org/)
[![Conventional Commits](https://img.shields.io/badge/conventional_commits-1.0.0-yellow.svg)](https://conventionalcommits.org/)

## Table of contents
- [Installation](#installation)
- [Usage](#usage)
- [Contributing](#contributing)

## Installation
1. Login to [Coherent's private npm registry](https://npm.registry.coherent.com.hk/).
2. Set up the following npm configuration. You can found your auth token by clicking info icon at the top right corner of private npm registry website.
    ```bash
    npm config set @form-builder:registry https://npm.registry.coherent.com.hk
    npm config set //npm.registry.coherent.com.hk/:_authToken AUTH_TOKEN
    npm config set //npm.registry.coherent.com.hk/:always-auth true
    ```
3. Install via npm or yarn
    ```bash
    npm i @form-builder/core @form-builder/renderer-antd
    ```
    or 
    ```bash
    yarn add @form-builder/core @form-builder/renderer-antd
    ```

## Usage
  ```javascript
  import { useState } from 'react';
  import FormBuilder from '@form-builder/core';
  import { renderer, cell } from '@form-builder/renderer-antd';

  const schema = {
    properties: {
      name: {
        type: 'string'
      }
    }
  };

  const uischema = {
    type: 'Control',
    scope: '#/properties/name'
  };

  const form () => {
    const [data, setData] = useState({});

    return (
      <FormBuilder
        schema={schema}
        uischema={uischema}
        data={data}
        renderer={renderer}
        cell={cell}
        onChange={({ errors, data }) => setData(data)}
      />
    );
  };
  ```

## Contributing
Please refer to [CONTRIBUTING.md](.github/CONTRIBUTING.md)