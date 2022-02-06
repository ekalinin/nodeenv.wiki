Who Uses Nodeenv?
=================

Projects that use nodeenv

edx
---

```bash
➥ curl -s https://raw.githubusercontent.com/edx/edx-platform/master/requirements/edx/base.txt | grep nodeenv
nodeenv==1.1.1
➥ curl -s https://raw.githubusercontent.com/edx/credentials/master/requirements/production.txt | grep nodeenv
nodeenv==1.1.2
➥ curl -s https://raw.githubusercontent.com/edx/edx-analytics-dashboard/master/requirements/production.txt | grep nodeenv
nodeenv==1.1.2	# BSD
```

OpenStack
---------

```bash
➥ curl -s https://raw.githubusercontent.com/openstack/requirements/master/global-requirements.txt | grep nodeenv
nodeenv>=0.9.4 # BSD License
```

HSReplay.net
------------

[requirements.txt (GitHub)](https://github.com/HearthSim/HSReplay.net/blob/master/requirements/web.txt)


pre-commit.com
--------------

```bash
➥ $ curl -s https://pre-commit.com/ | grep -i nodeenv
<li>node: See <a href="https://github.com/ekalinin/nodeenv#advanced">nodeenv</a>.</li>
```

sailing-channels.com
--------------

[Website](https://sailing-channels.com) & [Code](https://github.com/sailingchannels/website)

Galaxy
------

https://galaxyproject.org
https://github.com/galaxyproject/galaxy

Lambdas in Python with Serverless.com
-------

[Description](https://dltj.org/article/starting-python-serverless-project/) and [project template](https://github.com/dltj/serverless-framework)