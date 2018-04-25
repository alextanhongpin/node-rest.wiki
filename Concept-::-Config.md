Given that we have a simple program `index.js`:

```js
// index.js
console.log(`ENV1=${process.env.ENV1}, type=${typeof process.env.ENV1}`)
console.log(`ENV2=${process.env.ENV2}, type=${typeof process.env.ENV2}`)
console.log(`ENV3=${process.env.ENV3}, type=${typeof process.env.ENV3}`)
console.log(`ENV4=${process.env.ENV4}, type=${typeof process.env.ENV4}`)
```

We can pass configs through environment variables, e.g `process.env.YOUR_ENV_NAME`:

```bash
# When starting a nodejs program
$ ENV1=foo ENV2=[1,2,3] ENV3=10 ENV4=false node index.js
```

Output:

```bash
ENV1=foo, type=string
ENV2=[1,2,3], type=string
ENV3=10, type=string
ENV4=false, type=string
```

Note that the output will be strings by default, which can be undesired. That is why we use external library such as `convict` to parse them.


## With convict module

We have a `config.js` file that defines the environment variables. There are several advantages here:

- explicitly define what environment variables we are using
- force type conversion (from string to desired type)
- serve as documentation

```js
// config.js
const convict = require('convict')

const config = convict({
  env1: {
    doc: 'Example string',
    format: String,
    default: process.env.ENV1,
    env: 'ENV1'
  },
  env2: {
    doc: 'Example array',
    format: Array,
    default: process.env.ENV2,
    env: 'ENV2'
  },
  env3: {
    doc: 'Example integer',
    format: Number,
    default: process.env.ENV3,
    env: 'ENV3'
  },
  env4: {
    doc: 'Example boolean',
    format: Boolean,
    default: process.env.ENV4,
    env: 'ENV4'
  }
})

const validated = config.validate({ allowed: 'strict' })

module.exports = validated
```

And at our `index.js`:

```js
const config = require('./config.js')

console.log('Array conversion does not work well...', config.get('env2'))

console.log(`ENV1=${config.get('env1')}, type=${typeof config.get('env1')}`)
console.log(`ENV2=${config.get('env2')}, type=${typeof config.get('env2')}`)
console.log(`ENV3=${config.get('env3')}, type=${typeof config.get('env3')}`)
console.log(`ENV4=${config.get('env4')}, type=${typeof config.get('env4')}`)
```

Run the program:

```bash
$ ENV1=foo ENV2=[1,2,3] ENV3=10 ENV4=false node index.js
```

Output:

```bash
Array conversion does not work well... [ '[1', '2', '3]' ]
ENV1=foo, type=string
ENV2=[1,2,3], type=object
ENV3=10, type=number
ENV4=false, type=boolean
```