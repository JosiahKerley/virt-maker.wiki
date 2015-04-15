# Step Providers

## New Provider Design
### Hooks
* Pre - Executed before buildchain is resolved
* Build - Executes the build
* Post  - Executed after build is complete

### Example
    #!/usr/bin/python
    def pre(marshal):
      link = marshal['link'] # Dict: Current buildchain link
      image = marshal['image'] # Class instance: Provides the ability to mount/unmount chain images
      status = marshal['status'] # Str/Bool/Int: Chain status (0/None/False will halt)
      messages = marshal['messages'] # List: Default inter-provider message queue
      settings = marshal['settings'] # Dict: Program settings
      buildchain = marshal['buildchain'] # Dict: Buildchain
