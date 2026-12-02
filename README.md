# CI/CD Final Project — Hit Counter Service

This project uses a Python Flask REST API to create, read, list, increment and delete named counters. It is based on IBM's CI/CD Tools and Practices final project template.

## Continuous integration

The GitHub Actions workflow in `.github/workflows/workflow.yml` installs dependencies, checks code quality with Flake8 and runs the existing unit tests with Nose.

## Setup

In the IBM lab environment, run:

```bash
bash bin/setup.sh
```

Exit the shell and open a new one to activate the Python virtual environment. With Python 3.9, the checks can also be run locally:

```bash
pip install -r requirements.txt
flake8 service tests --count --max-line-length=127 --statistics
nosetests -v --with-spec --spec-color
```

## License and attribution

Based on the IBM Skills Network [CI/CD Final Project Template](https://github.com/ibm-developer-skills-network/vselh-ci-cd-final-project-template).

Licensed under the Apache License. See [LICENSE](/LICENSE).
