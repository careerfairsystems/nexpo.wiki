<div align="center">
<img src="https://tlth.s3.eu-west-1.amazonaws.com/images/68/thumb_ARKAD_logga-01.png"/>
<h1>ARKAD TEKNOLOGKÅREN LTH 2017</h1>
</div>

# 1. Change History
- Added following requirements
  - Form: 4.1.2.2., 4.1.2.4., 4.1.2.5.
  - Exhibitor: 4.1.3.2. - 4.1.3.7.
  - Pricing: 4.1.4.
  - Exporting: 4.1.5.
- Modified following requirements:
  - Form: 4.1.2.1.
- Added the _modifiable user_ as a user alternative.

# 2. Introduction
## 2.1. Definition
The ARKAD _Nexpo_ system has the purpose to replace the current fair system used [_Jexpo_](http://jexpo.se/).

## 2.2. Purpose
The purpose of implementing this system is to further develop ARKAD's internal systems, withdrawing a subscription from the current expo-system, [_Jexpo_](http://jexpo.se/).

## 2.3. Scope
The scope is to make a secure, usable and simple system that can contain all the information needed about the fair. The time scope is primarily within 2017.

## 2.4. Goals
- Develop a completely general system, making it possible to use many years to come without having to implement new functionality.
- Develop a usable system.
- Develop a system containing every important part within [_Jexpo_](http://jexpo.se/).

# 3. General Description
- An _admin user_ has permission to do everything within the system
- A _modifiable user_ includes the permissions of a _standard user_ but also write permissions are modifiable by _admin_.
- A _standard user_ has permission to read.
- A _configuration_ contains the information about the current years fair.

# 4. Specific Requirements
## 4.1. Functional Requirements
### 4.1.1. Configuration Requirements
- 4.1.1.1. The current configuration contains information about all the exhibitors, where information is gathered from registration forms and visualized through a list.
- 4.1.1.2. The current configuration contains information about the members in ARKAD project group.
- 4.1.1.3. A new _configuration_ can be created by _admin_.

### 4.1.2. Form Requirements
- 4.1.2.1. A form can be created by _admin_. _(A good starting point on which kinds of question types should be implemented, could be gathered from Google Forms)_
- 4.1.2.2. A form can be modified by _admin_.
- 4.1.2.3. A form render can embed the form on a website. _(Example of embedded code can be seen below)_
```
<!-- BEGIN Podio web form -->
<script src="https://podio.com/form.js"></script>
<div class="podio-form">Webform by podio</div>
```
- 4.1.2.4 During creation or modification state, _admin_ can give _rw-permission_ to certain _modifiable_ users on specific fields received from companies.
- 4.1.2.5. A certain sort of field can be connected with an item on the _pricing_ list.
- 4.1.2.6. When a _company_  fills out a form, a total cost is to be calculated, viewing the extra choices in the end of the form, but also beside the field. See figure 4.1 and 4.2 in [requirements-0.2](https://github.com/careerfairsystems/nexpo/blob/master/documentation/requirements-0.2-arkad-nexpo.pdf). _(Prices are gathered from the *pricing list*)_

### 4.1.3. Exhibitor Requirements
- 4.1.3.1. An _exhibitor_ is created when a company registers through answering a form.
- 4.1.3.2. An _exhibitor_ can log in with given username and password.
- 4.1.3.3. When logged in, the _exhibitor_ can view the information the _exhibitor_ has given.
- 4.1.3.4. If any change of information is made by a _modified user_ the _exhibitor_ will be notified by email.
- 4.1.3.5 If any change is made the _exhibitor_ will need to log in to attest the changes.
- 4.1.3.6. The _exhibitor_ can make changes to the information given until a certain date.
- 4.1.3.7. After the deadline on making changes, and register to the fair, specific fields can be unlocked by _admin_, making it possible to make changes to the information, by either users or the _exhibitor_. (See figure 4.3 in [requirements-0.2](https://github.com/careerfairsystems/nexpo/blob/master/documentation/requirements-0.2-arkad-nexpo.pdf))

### 4.1.4. Pricing Requirements
- 4.1.4.1. The pricing list contains different items, i.e. pallet, with corresponding costs.
- 4.1.4.2. _Admin_ can modify, delete and add items and costs.

### 4.1.5. Exporting Requirements
- 4.1.5.1. All the _exhibitors_ with information can be exported to an excel document.

## 4.2. Quality Requirements

# 5. Manual

# 6. Possible Further Development
Develop an invoice function generating and sending all invoices at one click.

<div align="center">
  <h1>ARKAD TEKNOLOGKÅREN LTH</h1>
  <img src="https://tlth.s3.eu-west-1.amazonaws.com/images/141/thumb_bl_C3_A5_m_C3_A4rke.png"/>
</div>
