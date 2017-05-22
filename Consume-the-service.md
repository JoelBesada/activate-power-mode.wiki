# Consume the service

activate-power-mode provides a service so you can consume and register your own plugins, effects and flow.
It's as easy as declare in your package's package.json the following:

```json
{
  "consumedServices": {
     "activate-power-mode": {
       "versions": {
         "^1.0.0": "consumeActivatePowerModeServiceV1"
       }
     }
   }
}
```

and in your package's main file:
```javascript
'use babel'

module.exports = {
  activate() {},
  consumeActivatePowerModeServiceV1(service) {
    // register what you want with the service
  },
}
```

## Package dependency

Optionally, you can use the [atom-package-deps](https://github.com/steelbrain/package-deps) node module to define a dependency for the activate-power-mode package and ask to install it.

![deps](https://cloud.githubusercontent.com/assets/10590799/26296817/fb8b2960-3e95-11e7-9a13-3fbe05228572.png)

Install it with:
```bash
npm install atom-package-deps --save
```
define the dependency in your package's package.json:
```json
{
  "package-deps": ["activate-power-mode"]
}
```
and in your activate ask for the requirement:
```javascript
'use babel'

module.exports = {
  activate() {
    require('atom-package-deps').install('your-package-name');
  },
  consumeActivatePowerModeServiceV1(service) {
    // register what you want with the service
  },
}
```