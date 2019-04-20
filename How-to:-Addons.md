This document will explain basic flow of Addons in BriskLimbs and we'll build a simple addon to say hello to users on website.

### Table of contents
- [Why build addons](#why-build-addons)
- [Addon hooks](#addon-hooks)
- [Addon triggers](#addon-triggers)
- [HelloWorld Addon](#helloworld-addon)

### Why build addons 
Addons are small bundles of functionality that can be added on top of BriskLimbs core features. There are multiple benefits of developing new features using addons instead of making changes to the core.

- Easy for users to enabled or disable specific functionality
- Core bugs are easy to debug and if a an addon breaks, you can quickly restore site by simply disabling it
- They are easier to developer and maintain 

### Addon Hooks
Hooks are functions that can be registered for using in Twig templates. Addon hooks are optional because BriskLimbs supports a global hook function "hook" for calling any PHP function in Twig templates but it is better if you manually register addon hooks for better code readability. Here is [how to register addon hook in BriskLimbs](https://github.com/briskLimbs/briskLimbs/wiki/Class:-Addons#addHook)

### Addon Triggers
### HelloWorld Addon
