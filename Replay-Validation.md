Validation is necessary to ensure that we don't import something that we don't know how to handle, preventing issues that would be difficult and time-consuming to troubleshoot compared to knowing immediately that the replay itself is at fault. This also guards against changes made to the format of the events being recorded from TagPro.

Initially validation was done using [is-my-json-valid](https://github.com/mafintosh/is-my-json-valid) on the [`dev`](https://github.com/chrahunt/TagProReplays/blob/dev/src/js/modules/validate.js) branch, but since then [ajv](https://github.com/epoberezkin/ajv) has supplanted it as the fastest, so the implementation for 1.3.10 uses that.

[JSON schema validation in chrome packaged app](http://stackoverflow.com/questions/34771584/json-schema-validation-in-chrome-packaged-app/34792618)

We have two options for using ajv in the privileged background page of the extension:

1. Compile as part of a build step using [ajv-pack](https://github.com/epoberezkin/ajv-pack/issues/8) and then require the JS modules directly (increases the size of the compiled background page) or move the compiled modules to the extension directory and load dynamically at runtime
2. Move ajv to a sandboxed iframe and communicate with it

The first option is simpler but blocked by an issue in ajv-pack [here](https://github.com/epoberezkin/ajv-pack/issues/8). I have an initial implementation of this solution on [this](https://github.com/chrahunt/TagProReplays/tree/ajv-pre-compile) branch.