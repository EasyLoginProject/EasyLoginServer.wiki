# General informations

A user identity contain various kind of informations with access rules based on the requester identity and location (managed computer or not).

Here you will find all general informations useful to interact with user data. A dedicated API documentation will exist to explain how to access. This page is only focussed on the goal of each data.

For each user identity, informations are organized by scope. A scope is always linked to an access rules.

Planned scopes are:
* Generic Account Informations;
* Corporate Directory Informations;
* Human Resources Informations;
* Authentication Informations;
* App Centric Informations;

## Generic Account Informations

Generic account informations contain all basic informations related to the identity from a computer point of view.

|    Information     |     Nature    |     Usage     |
| ------------------ | ------------- | ------------- |
| Given Name         | String        | First name or equivalent  |
| Surname            | String        | Last name or equivalent  |
| Display Name       | String        | Name to show in most display field (system UI, mail sender's description, etc.)  |
| Short Name         | String        | A really short name for quick access and home folder (like a trichar or generated identifier). Must be unique  |
| Principal Name     | String        | In a form of an e-mail, address, should be use as the common login name for most services. Domain name used should be dedicated to the IT services and be different from the e-mail domain (like user@corp.example.com) |
| Numeric Unique ID  | Integer       | An incremental numeric ID starting from 1789 here for system who need id. Modern software should not use this kind of ID |
| Globally Unique ID | String        | An UUID used as globally unique ID that should be used by every software nowadays to uniquely identify an identity |

## Corporate Directory Informations
## Human Resources Informations
## Authentication Informations
## App Centric Informations