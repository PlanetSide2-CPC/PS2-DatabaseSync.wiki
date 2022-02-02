Welcome to **PS2-DatabaseSync** - the open source, planetside2 backend database update program.

This document provides the information needed to **develop and anylysts** the project.

# Quick Start

Before starting development, you need support from these three third-party dependencies.

```requirements.txt
setuptools==57.0.0
mysql-connector-python==8.0.28
websockets==10.1
```

Alternatively, you can choose to run setup.py to install automatically.

```sh
pip install .
```

## Subscription

> Remember to use asynchronous IO to accelerate the processing speed.

Follow the steps below to add a new event subscription.

1. Add a new event subscription in the configuration file.
2. Configure new event handling methods in database.py.
3. Add a conditional method to the event in __main__.py.
