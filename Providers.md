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

### Boilerplate
    #!/usr/bin/python
    def info():
      return('')
    def pre(marshal):
      return(marshal)
    def build(marshal):
      return(marshal)
    def post(marshal):
      return(marshal)

### Example - Copy file into image
    #!/usr/bin/python
    def info():
      return('Copies files into image')
    def pre(marshal):
      import re
      args = marshal['link']['arguments']
      regex = re.compile(
        r'^https?://'  # http:// or https://
        r'(?:(?:[A-Z0-9](?:[A-Z0-9-]{0,61}[A-Z0-9])?\.)+[A-Z]{2,6}\.?|'
        r'localhost|'  # localhost...
        r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})' # ...or ip
        r'(?::\d+)?'  # optional port
        r'(?:/?|[/?]\S+)$', re.IGNORECASE)
      if args is not None and regex.search(args):
        try:from urllib.request import urlretrieve
        except ImportError:from urllib import urlretrieve
        fname = args.split('/')[-1]
        if not os.path.isfile(fname):
          urlretrieve(args,fname)
        marshal['link']['arguments'] = fname
      return(marshal)
    def build(marshal):
      try:
        import shutil
        marshal['image'].mount()
        fname = marshal['link']['arguments']
        shutil.copy2('..%s','%s'%(fname,fname))
        marshal['image'].unmount()
      except:
        marshal['status'] = False
      return(marshal)
    def post(marshal):
      os.remove(marshal['link']['arguments'])
      return(marshal)
