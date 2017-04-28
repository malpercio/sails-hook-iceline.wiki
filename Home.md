# Iceline
Welcome to the docs to the only package that's like Waterline but cooler.

### Index
1. [About this package](#about-this-package)
1. [Installation](#installation)
1. [Configuration](#configuration)

## About this package
I noticed that something needed in waterline was a soft delete, so here it it. At least it's how this starts. If you have a request for a method that should be on a model, feel free to open an issue and explain me your idea. I bet someone out there needs itr too. (:

## Installation

```
npm install sails-hook-iceline
```

## Configuration
Yup. We need a bit of configuration. For every model that you want to soft delete, you need to add an attribute 
`deletedAt` as shown below.
```js
module.exports = {

  attributes: {

    name: {
            type: 'string',
            required: true
          },
    //... Even more attributes
    deletedAt:{
      type: 'integer',
      size: 64
    }
  }
};
```
With that done, you are ready to go.