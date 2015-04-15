# Step Providers

## New Provider Design
### Hooks
* Info - Provides non-build info (must be safe)
* Pre - Executed before buildchain is resolved (must be safe)
* Build - Executes the build (must be reentrant)
* Post  - Executed after build is complete (must be safe)

### The marshal
    marshal['link'] # Dict: Current buildchain link
    marshal['image'] # Class instance: Provides the ability to mount/unmount chain images
    marshal['status'] # Str/Bool/Int: Chain status (0/None/False will halt)
    marshal['messages'] # List: Default inter-provider message queue
    marshal['settings'] # Dict: Program settings
    marshal['buildchain'] # List of Dicts: Buildchain

### Example
    #!/usr/bin/python

    def info():
      return('This is some info about myself for man/help pages')
    def pre(marshal):
      return(marshal)
    def build(marshal):
      return(marshal)
    def post(marshal):
      return(marshal)