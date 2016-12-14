# how to use
## import

from openedoo.core.libs import getlib

print check_modul_available()

output
```
[{'url': u'https://api.github.com/repos/openedoo/modul_hello/contents/', 'url_requirement': u'https://api.github.com/repos/openedoo/modul_hello/contents/requirement.json', 'name': u'modul_hello'}, {'url': u'https://api.github.com/repos/openedoo/modul_coba/contents/', 'url_requirement': u'https://api.github.com/repos/openedoo/modul_coba/contents/requirement.json', 'name': u'modul_coba'}]
```

data = find_modul("modul_hello")
print data

output
```
{'url': u'https://api.github.com/repos/openedoo/modul_hello/contents/', 'url_requirement': u'https://api.github.com/repos/openedoo/modul_hello/contents/requirement.json'}
```

print check_modul_requirement(data['url_requirement'])	

> check requirement from modul_hello

output
```
{u'comment': u'testing modul openedoo', u'requirement': u'openedoo_core', u'pip_library': [], u'name': u'module_hello', u'version': u'0.0.1', u'path': u'/openedoo/'}
```

## use git clone

install_git(url="url_openedoo",directory="your directory",name_modul="name modul")