# Silverstripe campaignmonitor module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-campaignmonitor.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-campaignmonitor)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-campaignmonitor/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-campaignmonitor/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-campaignmonitor/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-campaignmonitor?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/campaignmonitor/version)](https://packagist.org/packages/sunnysideup/campaignmonitor)
[![License](https://poser.pugx.org/sunnysideup/campaignmonitor/license)](https://packagist.org/packages/sunnysideup/campaignmonitor)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/campaignmonitor/d/monthly)](https://packagist.org/packages/sunnysideup/campaignmonitor)


## TL;DR

Connects a Silverstripe Website with the Campaign Monitor
API. Here are some examples:

![Sign Up Page](docs/screenshots/SignupForm.png)

![Quick Sign Up Form](docs/screenshots/QuickSignupForm.png)

![Back-End](docs/screenshots/Backend.png)


### Developer

Nicolaas Francken [at] sunnysideup.co.nz


### Requirements

see composer.json


### Documentation

Please contact author for more details.

Any bug reports and/or feature requests will be
looked at in detail

We are also very happy to provide personalised support
for this module in exchange for a small donation.


### Installation Instructions

1. Find out how to add modules to SS and add module as per usual.
   You will need to add this module using composer
   e.g. `composer require sunnysideup/campaingmonitor`

2. Review configs and add entries to app/_config/config.yml
(or similar) as necessary.
In the _config/ folder of this module
you can usually find some examples of config options (if any).


### further setup

#### MUST DO FIRST

 * create client and list on the Campaign Monitor website.

 * set up the api details from Campaign Monitor in the _config/* files

 * create a sign up page in the CMS and link it to the list on Campaign Monitor

#### AVAILABLE FEATURES

 * The `Member` class gets a bunch of additional methods - see [`CampaignMonitorMemberDOD` Class](docs/en/code/decorators/CampaignMonitorMemberDOD.php)

 * set up sign-up page for Campaign Monitor list in the CMS for one or all lists. This page has a ton of features.

 * lots of API calls can be made through an API class. This class can be used as follows (example only):

```php

    private static $api = null;

    /**
     *
     * @return CampaignMonitorAPIConnector
     */
     public function getCMAPI(){
       if(!self::$api) {
         self::$api = CampaignMonitorAPIConnector::create();
         self::$api->init();
       }
       return self::$api;
     }

     function doSomething(){
       $api = $this->api();
       $api->doSomething();
       $api->doSomeMore();
     }
```

A full list of api calls can be found in the CampaignMonitorAPIConnector.

 * To test the API, you can visit /create-send-test/

 * adding a quick sign-up form on all your pages:

```php
    class Page_Controller extends ContentController {

        private static $allowed_actions = array (
            "CampaignMonitorStartForm" => true
        );

        function CampaignMonitorStartForm(){
            if($this->dataRecord instanceof CampaignMonitorSignupPage) {
            }
            else {
                $page = CampaignMonitorSignupPage::get_ready_ones()->first();
                if($page) {
                    return $page->CampaignMonitorStartForm($this);
                }
            }
        }

    }

```

and add this in the your template:

```html
    $CampaignMonitorStartForm
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/campaignmonitor
```

### Configuration



In the `_config` folder you will find the `campaignmonitor.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `campaignmonitor.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
