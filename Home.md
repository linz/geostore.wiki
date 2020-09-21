# Source Code Layout

```
├── cli             - command line interface code
├── infra           - AWS infrastructure code
├── .github         - CI/CD code
│   └── workflows
│       └── ci.yml
│       └── cd.yml
├── LICENSE.1
└── README.md
```


# Software Stack
* Python 3 - CLI
* [AWS Python CDK](https://aws.amazon.com/cdk/) - AWS infrastructure
    provisioning


# Software Development Conventions
## General
* submit Pull Request for all changes, wait for CI/CD passing and review
* use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
    style commit messages
* always provide scope for commit message type (ex.: `fix(infra): fixed xyz,
    feat(cli): new xyz)`
* use preferably 80 characters line limit (max 120)
* development code lives in `master` branch
* release code and tags lives in release branches. Release branch naming
    convention is `release-M.N`

# Python Development Conventions
* code must be checked by [Flake8](https://flake8.pycqa.org/en/latest/) and
    issue free
* code must be formatted by [Black](https://github.com/psf/black)


