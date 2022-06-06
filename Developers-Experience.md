We welcome contributions to the DEH-ReqIF Codebase, Please read the [Contribution](https://github.com/RHEAGROUP/DEH-ReqIF/blob/development/.github/CONTRIBUTING.md) Guidelines. These explain how to make a Pull Request and the style Guidelines.

## Tickets, Documentation and Code Review

GitHub is used as source repository, for ticketing to report [issues](https://github.com/RHEAGROUP/DEH-ReqIF/issues), to plan work in sprints and to perform Code Reviews using GitHub PR's.

## IDE

The core development team of the DEH-ReqIF makes use of **Visual Studio 2022**, the community edition can be downloaded [here](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16). We make use of [Jetbrains Resharper Ultimate](https://www.jetbrains.com/dotnet/) to make our developer lives easier.
The solution contains a .DotSettings file that contains the core developer team's preferred Resharper code styles and formats.

In order to get started with DEH-ReqIF development, [download VS2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022) and open the .sln file to load all the projects.

## Continuous Integration

[GitHub actions](https://github.com/RHEAGROUP/DEH-ReqIF/actions) are used to perform Continuous Integration:
  - CodeQL: semantic code analysis to find security vulnerabilities.
  - Build & Test & SonarQube: build, unit test/coverage, [SonarQube Quality analysis](https://sonarcloud.io/project/overview?id=RHEAGROUP_DEH-ReqIF)

## SonarQube Status:

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=coverage)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)
[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=RHEAGROUP_DEH-REQIF&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=RHEAGROUP_DEH-REQIF)